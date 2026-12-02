<template>
  <div class="weather" v-if="weatherData.adCode.city && weatherData.weather.weather">
    <span>{{ weatherData.adCode.city }}&nbsp;</span>
    <span>{{ weatherData.weather.weather }}&nbsp;</span>
    <span>{{ weatherData.weather.temperature }}℃</span>
    <span class="sm-hidden">
      &nbsp;{{
        weatherData.weather.winddirection?.endsWith("风")
          ? weatherData.weather.winddirection
          : weatherData.weather.winddirection + "风"
      }}&nbsp;
    </span>
    <span class="sm-hidden">{{ weatherData.weather.windpower }}&nbsp;级</span>
  </div>
  <div class="weather" v-else>
    <span>{{ weatherData.loading ? "天气加载中..." : weatherData.error }}</span>
  </div>
</template>

<script setup>
import { getAdcode, getWeather, getOtherWeather, getRegeo } from "@/api";
import { Error as ErrorIcon } from "@icon-park/vue-next";

// 高德开发者 Key
const mainKey = import.meta.env.VITE_WEATHER_KEY;
// 可选：固定城市 adcode；留空时先自动获取城市级天气，再用精确定位覆盖到区
const fixedCity = (import.meta.env.VITE_WEATHER_CITY || "").trim();

// 浏览器定位硬超时：超过 15 秒未返回结果就放弃精确定位
const BROWSER_LOCATION_TIMEOUT = 15000;

// 天气数据
const weatherData = reactive({
  loading: true,
  error: "天气数据获取失败",
  adCode: {
    city: null, // 城市或区
    adcode: null, // 城市编码
  },
  weather: {
    weather: null, // 天气现象
    temperature: null, // 实时气温
    winddirection: null, // 风向描述
    windpower: null, // 风力级别
  },
});

// 请求状态，用于防止城市级结果覆盖已经成功返回的区级结果
let preciseWeatherApplied = false;
let cityRequestDone = false;
let preciseRequestDone = false;
let lastError = null;

// 高德接口有时会返回数组或空数组，统一转成普通文本
const toText = (value) => (Array.isArray(value) ? value[0] : value);

// 应用天气结果
const applyWeather = (result, precise = false) => {
  if (!result?.weather?.weather) return;
  if (precise) preciseWeatherApplied = true;
  weatherData.adCode = {
    city: result.city || null,
    adcode: result.adcode || null,
  };
  weatherData.weather = result.weather;
  weatherData.loading = false;
};

// 根据 adcode 获取高德天气
const fetchAmapWeather = async (adcode, fallbackCity = null) => {
  const res = await getWeather(mainKey, adcode);
  if (res?.status !== "1") {
    throw new Error(res?.info || "天气接口返回异常");
  }
  const live = res.lives?.[0];
  if (!live) throw new Error("天气接口未返回有效数据");

  return {
    adcode,
    city: toText(live.city) || fallbackCity || null,
    weather: {
      weather: toText(live.weather),
      temperature: toText(live.temperature),
      winddirection: toText(live.winddirection),
      windpower: toText(live.windpower),
    },
  };
};

// 无高德 Key 时使用备用天气接口
const fetchOtherWeather = async () => {
  const res = await getOtherWeather();
  const data = res?.result;
  if (!data?.city?.name || !data?.condition?.condition) {
    throw new Error("备用天气接口未返回有效数据");
  }
  return {
    adcode: data.city.cityId,
    city: data.city.name,
    weather: {
      weather: data.condition.condition,
      temperature: data.condition.temp,
      winddirection: data.condition.windDir,
      windpower: data.condition.windLevel,
    },
  };
};

// 依次尝试多个公网 IP 接口
const getPublicIp = async () => {
  const providers = [
    async () => {
      const res = await fetch("https://myip.ipip.net/json");
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      return data?.data?.ip;
    },
    async () => {
      const res = await fetch("https://ipinfo.io/json");
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      return data?.ip;
    },
    async () => {
      const res = await fetch("https://checkip.amazonaws.com");
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return (await res.text()).trim();
    },
  ];

  for (const provider of providers) {
    try {
      const ip = (await provider())?.trim();
      if (ip) return ip;
    } catch {
      // 当前接口不可用时继续尝试下一个
    }
  }
  return null;
};

// 依次尝试多个 IP 经纬度接口
const getIpCoordinates = async () => {
  const providers = [
    async () => {
      const res = await fetch("https://ipinfo.io/json");
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      const loc = String(data.loc || "").split(",").map(Number);
      if (loc.length !== 2 || !loc.every(Number.isFinite)) return null;
      return { latitude: loc[0], longitude: loc[1] };
    },
    async () => {
      const res = await fetch("https://freeipapi.com/api/json");
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      if (!Number.isFinite(data.latitude) || !Number.isFinite(data.longitude)) return null;
      return { latitude: data.latitude, longitude: data.longitude };
    },
    async () => {
      const res = await fetch("https://ipwho.is/");
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      if (!data?.success || !Number.isFinite(data.latitude) || !Number.isFinite(data.longitude)) {
        return null;
      }
      return { latitude: data.latitude, longitude: data.longitude };
    },
  ];

  for (const provider of providers) {
    try {
      const coordinates = await provider();
      if (coordinates) return coordinates;
    } catch {
      // 当前接口不可用时继续尝试下一个
    }
  }
  return null;
};

// 页面加载后请求浏览器精确定位，用于定位到区
const getBrowserCoordinates = () =>
  new Promise((resolve, reject) => {
    if (!window.isSecureContext) {
      reject(new Error("当前不是安全上下文，无法使用浏览器定位"));
      return;
    }
    if (!navigator.geolocation) {
      reject(new Error("当前浏览器不支持定位"));
      return;
    }

    let settled = false;
    let timeoutId = null;

    const finish = (callback, value) => {
      if (settled) return;
      settled = true;
      if (timeoutId) clearTimeout(timeoutId);
      callback(value);
    };

    // 即使系统位置服务卡住或权限弹窗一直不返回，也保证 15 秒后放弃精确定位
    timeoutId = setTimeout(() => {
      finish(reject, new Error("浏览器定位超时"));
    }, BROWSER_LOCATION_TIMEOUT);

    navigator.geolocation.getCurrentPosition(
      (position) => {
        finish(resolve, {
          latitude: position.coords.latitude,
          longitude: position.coords.longitude,
        });
      },
      (error) => finish(reject, new Error(error.message || "浏览器定位失败")),
      {
        enableHighAccuracy: true,
        timeout: BROWSER_LOCATION_TIMEOUT,
        maximumAge: 300000,
      },
    );
  });

// 经纬度 + 高德逆地理编码，获取区级 adcode
const getRegeoResult = async (coordinates) => {
  const geo = await getRegeo(
    mainKey,
    `${coordinates.longitude},${coordinates.latitude}`,
  );
  if (geo?.status !== "1") {
    throw new Error(geo?.info || "高德逆地理编码失败");
  }

  const component = geo.regeocode?.addressComponent;
  const adcode = toText(component?.adcode);
  if (!adcode) throw new Error("逆地理编码结果中没有城市编码");

  return {
    adcode,
    city:
      toText(component?.district) ||
      toText(component?.city) ||
      toText(component?.province) ||
      null,
  };
};

// 获取城市级定位结果
const getCityLevelResult = async () => {
  if (!mainKey) return fetchOtherWeather();
  if (fixedCity) return fetchAmapWeather(fixedCity);

  let adcode = null;
  let city = null;

  try {
    const direct = await getAdcode(mainKey);
    if (direct?.status === "1") {
      adcode = toText(direct.adcode);
      city = toText(direct.city) || null;
    }
  } catch {
    adcode = null;
  }

  if (!adcode) {
    try {
      const ip = await getPublicIp();
      if (ip) {
        const explicit = await getAdcode(mainKey, ip);
        if (explicit?.status === "1") {
          adcode = toText(explicit.adcode);
          city = toText(explicit.city) || null;
        }
      }
    } catch {
      adcode = null;
    }
  }

  if (adcode) return fetchAmapWeather(adcode, city);

  try {
    const coordinates = await getIpCoordinates();
    if (coordinates) {
      const location = await getRegeoResult(coordinates);
      return fetchAmapWeather(location.adcode, location.city);
    }
  } catch {
    // 继续走最终失败提示
  }

  throw new Error("无法获取当前城市，请配置 VITE_WEATHER_CITY");
};

// 两个请求都结束后，如果仍没有天气，才显示失败
const finishIfNeeded = () => {
  if (weatherData.weather.weather) return;
  if (!cityRequestDone || !preciseRequestDone) return;
  weatherData.loading = false;
  onError("天气信息获取失败", lastError);
};

// 先加载城市级天气，尽快显示
const loadCityLevelWeather = async () => {
  try {
    const result = await getCityLevelResult();
    // 如果区级天气已经先返回，就不要再被城市级结果覆盖
    if (!preciseWeatherApplied) applyWeather(result, false);
  } catch (err) {
    if (!lastError) lastError = err;
  } finally {
    cityRequestDone = true;
    finishIfNeeded();
  }
};

// 同时请求浏览器精确定位，成功后直接覆盖城市级天气
const loadPreciseWeather = async () => {
  try {
    if (!mainKey || fixedCity) return;
    const coordinates = await getBrowserCoordinates();
    const location = await getRegeoResult(coordinates);
    const result = await fetchAmapWeather(location.adcode, location.city);
    applyWeather(result, true);
  } catch (err) {
    if (!lastError) lastError = err;
  } finally {
    preciseRequestDone = true;
    finishIfNeeded();
  }
};

// 报错信息
const onError = (message, error) => {
  ElMessage({
    message,
    icon: h(ErrorIcon, {
      theme: "filled",
      fill: "#efefef",
    }),
  });
  console.error(message, error ?? "");
};

onMounted(() => {
  // 城市级和精确定位同时开始，谁先成功谁先显示，精确定位成功后会覆盖
  loadCityLevelWeather();
  loadPreciseWeather();
});
</script>
