import { Buffer } from 'node:buffer';
if (!globalThis.Buffer) globalThis.Buffer = Buffer;

// ==========================================
// Base64 & Safe Helpers
// ==========================================
function base64DecodeSafe(str) {
  let s = String(str || "").replace(/\s+/g, "").replace(/-/g, "+").replace(/_/g, "/");
  while (s.length % 4 !== 0) s += "=";
  return Buffer.from(s, "base64");
}

// پروتکل‌های سازگار همزمان در هر ۳ هسته (Xray, Clash/Mihomo, Sing-box)
var ALLOWED_3WAY_PROTOCOLS = new Set([
  "vless", "hysteria2", "hy2", "vmess", "trojan",
  "ss", "shadowsocks", "tuic", "wg", "wireguard",
  "ssr", "shadowsocksr", "hy", "hysteria", "ssh",
  "shadowtls", "anytls", "snell", "naive",
  "socks", "socks5", "http", "https",
  "masque", "shadowquic", "trusttunnel", "sudoku",
  "mieru", "easytier", "tailscale", "tailcat"
]);

function normalizeProto(proto) {
  proto = String(proto || "").toLowerCase().trim();
  if (proto === "ss") return "shadowsocks";
  if (proto === "ssr") return "shadowsocksr";
  if (proto === "hy2") return "hysteria2";
  if (proto === "hy") return "hysteria";
  if (proto === "wg") return "wireguard";
  if (proto === "socks") return "socks5";
  if (proto === "https") return "http";
  if (proto === "tailcat") return "tailscale";
  return proto;
}

// حافظه موقت برای اسلاگ‌ها و ادمین در صورت عدم بایندینگ KV
var MEM_SLUGS = new Map();
var MEM_SLUG_INDEX = new Set();
var MEM_ADMIN_PASSWORD = null;

// لیست سورس‌های عمومی پیش‌فرض
var DEFAULT_SUBS = [
  "https://raw.githubusercontent.com/10ium/VpnClashFaCollector/main/sub/tested/ping_passed.txt",
  "https://raw.githubusercontent.com/10ium/multi-proxy-config-fetcher/refs/heads/main/configs/proxy_configs.txt",
  "https://raw.githubusercontent.com/10ium/HiN-VPN/main/subscription/normal/mix",
  "https://raw.githubusercontent.com/10ium/V2Hub3/main/merged",
  "https://raw.githubusercontent.com/10ium/V2RayAggregator/refs/heads/master/Eternity.txt",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/protocols/hysteria",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/protocols/reality",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/ir/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/ae/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/tr/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/om/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/jo/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/iq/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/hu/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/gr/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/bh/mixed",
  "https://raw.githubusercontent.com/10ium/telegram-configs-collector/main/countries/am/mixed",
  "https://raw.githubusercontent.com/roosterkid/openproxylist/refs/heads/main/V2RAY_RAW.txt",
  "https://raw.githubusercontent.com/Rayan-Config/C-Sub/refs/heads/main/configs/proxy.txt",
  "https://raw.githubusercontent.com/Freedom-Guard-Builder/Freedom-Finder/refs/heads/main/out/mixed_configs.txt",
  "https://raw.githubusercontent.com/MahsaNetConfigTopic/config/refs/heads/main/xray_final.txt",
  "https://raw.githubusercontent.com/mahsanet/MahsaFreeConfig/refs/heads/main/mtn/sub_1.txt",
  "https://raw.githubusercontent.com/mahsanet/MahsaFreeConfig/refs/heads/main/mtn/sub_2.txt",
  "https://raw.githubusercontent.com/mahsanet/MahsaFreeConfig/refs/heads/main/mci/sub_2.txt",
  "https://raw.githubusercontent.com/mahsanet/MahsaFreeConfig/refs/heads/main/mci/sub_1.txt",
  "https://raw.githubusercontent.com/maimengmeng/mysub/refs/heads/main/valid_content.txt",
  "https://v2.alicivil.workers.dev/?list=mix&count=500&shuffle=false&unique=false"
];

function parseYamlValue(str) {
  if (str == null) return "";
  str = String(str).trim();
  if (str.startsWith('"') && str.endsWith('"') || str.startsWith("'") && str.endsWith("'")) {
    return str.slice(1, -1);
  }
  if (str === "true") return true;
  if (str === "false") return false;
  if (/^-?\d+$/.test(str)) return parseInt(str, 10);
  if (/^-?\d+\.\d+$/.test(str)) return parseFloat(str);
  if (str.startsWith("[") && str.endsWith("]")) {
    try {
      const jsonLike = str.replace(/'/g, '"');
      return JSON.parse(jsonLike);
    } catch {
      return str.slice(1, -1).split(",").map((s) => s.trim().replace(/^['"]|['"]$/g, "")).filter(Boolean);
    }
  }
  return str;
}
function parseMihomoYaml(rawText, fileName = "Mihomo") {
  const text = String(rawText || "");
  const lines = text.split(/\r?\n/);
  const proxies = [];
  let inProxies = false;
  let currentProxy = null;
  let currentSubKey = null;
  let proxiesIndent = 0;
  if (!/^proxies\s*:/im.test(text) && /^\s*-\s*(name|type|server|uuid|password)\s*:/m.test(text)) {
    inProxies = true;
  }
  for (let i2 = 0; i2 < lines.length; i2++) {
    const rawLine = lines[i2];
    const trimmed = rawLine.trim();
    if (!trimmed || trimmed.startsWith("#")) continue;
    if (/^proxies\s*:/i.test(trimmed) && !rawLine.startsWith(" ") && !rawLine.startsWith("	")) {
      inProxies = true;
      continue;
    }
    if (inProxies && /^[a-zA-Z0-9_-]+\s*:/i.test(trimmed) && !rawLine.startsWith(" ") && !rawLine.startsWith("	")) {
      inProxies = false;
      if (currentProxy) {
        proxies.push(currentProxy);
        currentProxy = null;
      }
      continue;
    }
    if (!inProxies) continue;
    const matchItem = rawLine.match(/^(\s*)-\s*(.*)$/);
    if (matchItem) {
      const indent = matchItem[1].length;
      if (proxiesIndent === 0) {
        proxiesIndent = indent;
      }
      if (indent > proxiesIndent) {
        if (currentProxy && currentSubKey) {
          if (!Array.isArray(currentProxy[currentSubKey])) currentProxy[currentSubKey] = [];
          const subRest = matchItem[2].trim();
          if (subRest.includes(":")) {
            const colonIdx = subRest.indexOf(":");
            const subK = subRest.slice(0, colonIdx).trim();
            const subV = subRest.slice(colonIdx + 1).trim();
            const subObj = {};
            subObj[subK] = parseYamlValue(subV);
            currentProxy[currentSubKey].push(subObj);
          } else {
            currentProxy[currentSubKey].push(parseYamlValue(subRest));
          }
        }
        continue;
      }
      if (currentProxy) {
        proxies.push(currentProxy);
      }
      currentProxy = {};
      currentSubKey = null;
      const rest = matchItem[2].trim();
      if (rest.startsWith("{") && rest.endsWith("}")) {
        try {
          const jsonStr = rest.replace(/([a-zA-Z0-9_-]+)\s*:/g, '"$1":').replace(/:\s*'([^']*)'/g, ':"$1"');
          const obj = JSON.parse(jsonStr);
          Object.assign(currentProxy, obj);
          continue;
        } catch {
        }
      }
      if (rest) {
        const colonIdx = rest.indexOf(":");
        if (colonIdx !== -1) {
          const k = rest.slice(0, colonIdx).trim();
          const v = rest.slice(colonIdx + 1).trim();
          currentProxy[k] = parseYamlValue(v);
        }
      }
      continue;
    }
    if (currentProxy) {
      const matchProp = rawLine.match(/^(\s+)([a-zA-Z0-9_-]+)\s*:\s*(.*)$/);
      if (matchProp) {
        const indent = matchProp[1].length;
        const key = matchProp[2];
        const val = matchProp[3].trim();
        if (indent > 4 && currentSubKey) {
          if (Array.isArray(currentProxy[currentSubKey]) && currentProxy[currentSubKey].length > 0 && typeof currentProxy[currentSubKey][currentProxy[currentSubKey].length - 1] === "object") {
            currentProxy[currentSubKey][currentProxy[currentSubKey].length - 1][key] = parseYamlValue(val);
          } else {
            if (!currentProxy[currentSubKey] || typeof currentProxy[currentSubKey] !== "object") currentProxy[currentSubKey] = {};
            currentProxy[currentSubKey][key] = parseYamlValue(val);
          }
        } else {
          if (!val) {
            currentSubKey = key;
            currentProxy[key] = {};
          } else {
            currentSubKey = null;
            currentProxy[key] = parseYamlValue(val);
          }
        }
      }
    }
  }
  if (currentProxy) {
    proxies.push(currentProxy);
  }
  const providerUrls = extractProxyProviderUrls(text);
  if (proxies.length === 0 && providerUrls.length === 0) {
    throw new Error("\u0647\u06CC\u0686 \u067E\u0631\u0648\u06A9\u0633\u06CC \u0645\u0639\u062A\u0628\u0631\u06CC \u062F\u0631 \u0628\u062E\u0634 proxies \u06CC\u0627 proxy-providers \u0641\u0627\u06CC\u0644 YAML \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.");
  }
  const profiles = proxies.map((p) => {
    let typ = String(p.type || "").toLowerCase();
    const reality = p["reality-opts"] || {};
    if (!typ || typ === "proxy" || typ === "generic" || typ === "custom") {
      if (reality["public-key"] || p.flow || p.uuid) typ = "vless";
      else if (p.alterId !== void 0) typ = "vmess";
      else if (p.cipher) typ = "ss";
      else if (p.password) typ = "trojan";
      else typ = "vless";
    }
    const ws = p["ws-opts"] || {};
    const grpc = p["grpc-opts"] || {};
    const h2 = p["h2-opts"] || {};
    const network = p.network || (p["ws-opts"] ? "ws" : p["grpc-opts"] ? "grpc" : "tcp");
    const firstPeer = Array.isArray(p.peers) && p.peers.length > 0 && typeof p.peers[0] === "object" ? p.peers[0] : {};
    const awg = p["amnezia-wg-option"] || p["amnezia-option"] || p.amnezia || {};
    return {
      name: p.name || `${typ.toUpperCase()}-${p.server || firstPeer.server || "Server"}`,
      protocol: typ === "ss" ? "shadowsocks" : typ,
      server: p.server || firstPeer.server || "127.0.0.1",
      serverPort: p.port || firstPeer.port || 443,
      uuid: p.uuid || p.password || "",
      password: p.password || p.uuid || "",
      flow: p.flow || "",
      network,
      path: ws.path || h2.path || "",
      host: ws.headers?.Host || (Array.isArray(h2.host) ? h2.host[0] : h2.host) || p.servername || "",
      serviceName: grpc["grpc-service-name"] || "",
      security: reality["public-key"] ? "reality" : p.tls ? "tls" : "none",
      tls: Boolean(p.tls),
      reality: Boolean(reality["public-key"]),
      sni: p.servername || p.sni || "",
      fingerprint: p["client-fingerprint"] || "chrome",
      publicKey: reality["public-key"] || p["public-key"] || p.publicKey || firstPeer["public-key"] || firstPeer.publicKey || "",
      shortId: reality["short-id"] || "",
      // Shadowsocks
      method: p.cipher || "",
      // Wireguard / Masque / AmneziaWG
      privateKey: p["private-key"] || p.privateKey || "",
      secretKey: p["private-key"] || p.privateKey || "",
      localAddress: p.ip || "",
      ip: p.ip || "",
      udp: p.udp !== void 0 ? Boolean(p.udp) : true,
      remoteDnsResolve: p["remote-dns-resolve"] !== void 0 ? Boolean(p["remote-dns-resolve"]) : true,
      dns: p.dns || [],
      allowedIPs: firstPeer["allowed-ips"] || p["allowed-ips"] || "0.0.0.0/0",
      persistentKeepalive: firstPeer["persistent-keepalive"] || p["persistent-keepalive"] || p.keepalive,
      reserved: p.reserved || firstPeer.reserved,
      amneziaOptions: Object.keys(awg).length > 0 ? awg : void 0,
      jc: awg.jc ?? p.jc,
      jmin: awg.jmin ?? p.jmin,
      jmax: awg.jmax ?? p.jmax,
      s1: awg.s1 ?? p.s1,
      s2: awg.s2 ?? p.s2,
      h1: awg.h1 ?? p.h1,
      h2: awg.h2 ?? p.h2,
      h3: awg.h3 ?? p.h3,
      h4: awg.h4 ?? p.h4,
      i1: awg.i1 ?? p.i1,
      // Hysteria2
      auth: p.auth || p.password || "",
      obfs: p.obfs || ""
    };
  });
  return {
    type: "mihomo",
    name: fileName.replace(/\.ya?ml$/i, "") || "Mihomo",
    profiles,
    rawProxies: proxies,
    providerUrls
  };
}
function extractProxyProviderUrls(text) {
  const urls = [];
  const ppMatch = String(text || "").match(/proxy-providers\s*:\s*([\s\S]*?)(?=\n[a-zA-Z0-9_-]+\s*:|$)/i);
  if (ppMatch) {
    const block = ppMatch[1];
    const re = /url\s*:\s*["']?(https?:\/\/[^\s"'#]+)["']?/gi;
    let m;
    while ((m = re.exec(block)) !== null) {
      if (!urls.includes(m[1])) {
        urls.push(m[1]);
      }
    }
  }
  return urls;
}
async function parseMihomoYamlAsync(rawText, fileName = "Mihomo", fetchFn = fetch) {
  let parsed = null;
  try {
    parsed = parseMihomoYaml(rawText, fileName);
  } catch (e) {
    const providerUrls = extractProxyProviderUrls(rawText);
    if (providerUrls.length === 0) throw e;
    parsed = {
      type: "mihomo",
      name: fileName.replace(/\.ya?ml$/i, "") || "Mihomo",
      profiles: [],
      rawProxies: [],
      providerUrls
    };
  }
  const allProfiles = [...parsed.profiles || []];
  const rawAll = [...parsed.rawProxies || []];
  if (parsed.providerUrls && parsed.providerUrls.length > 0) {
    const promises = parsed.providerUrls.slice(0, 15).map(async (url) => {
      try {
        const controller = new AbortController();
        const timeoutId = setTimeout(() => controller.abort(), 8e3);
        const res = await fetchFn(url, {
          headers: { "User-Agent": "ClashMeta/v1.18.0 Mihomo/1.18.0 sing-box/1.9.0" },
          signal: controller.signal
        });
        clearTimeout(timeoutId);
        if (!res.ok) return;
        const subYaml = await res.text();
        let subParsed = null;
        try {
          subParsed = parseMihomoYaml(subYaml, url);
        } catch {
        }
        if (subParsed?.profiles && subParsed.profiles.length > 0) {
          allProfiles.push(...subParsed.profiles);
        }
        if (subParsed?.rawProxies) {
          rawAll.push(...subParsed.rawProxies);
        }
      } catch (e) {
        console.warn("Proxy-provider fetch skipped:", url, e.message);
      }
    });
    await Promise.allSettled(promises);
  }
  if (allProfiles.length === 0) {
    throw new Error("\u0647\u06CC\u0686 \u067E\u0631\u0648\u06A9\u0633\u06CC \u0645\u0639\u062A\u0628\u0631\u06CC \u062F\u0631 \u0628\u062E\u0634 proxies \u06CC\u0627 proxy-providers \u0641\u0627\u06CC\u0644 YAML \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.");
  }
  return {
    type: "mihomo",
    name: fileName.replace(/\.ya?ml$/i, "") || "Mihomo",
    profiles: allProfiles,
    rawProxies: rawAll,
    providerUrls: parsed.providerUrls
  };
}

// src/parsers/singbox_parser.js
function parseSingboxJson(rawText, fileName = "Sing-box") {
  let text = String(rawText || "").trim();
  let data;
  try {
    data = JSON.parse(text);
  } catch {
    throw new Error("\u0642\u0627\u0644\u0628 \u0641\u0627\u06CC\u0644 Sing-box \u0646\u0627\u0645\u0639\u062A\u0628\u0631 \u0627\u0633\u062A (JSON \u0645\u0639\u062A\u0628\u0631 \u06CC\u0627\u0641\u062A \u0646\u0634\u062F).");
  }
  let outbounds = [];
  if (Array.isArray(data)) {
    outbounds = data;
  } else if (Array.isArray(data.outbounds)) {
    outbounds = data.outbounds;
  } else if (data.type && data.server) {
    outbounds = [data];
  } else {
    throw new Error("\u0647\u06CC\u0686 \u0628\u062E\u0634 outbounds \u0645\u0639\u062A\u0628\u0631\u06CC \u062F\u0631 \u0641\u0627\u06CC\u0644 Sing-box \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.");
  }
  const SYSTEM_OUTBOUND_TYPES = /* @__PURE__ */ new Set(["direct", "block", "dns", "selector", "urltest"]);
  const profiles = [];
  for (const o of outbounds) {
    const typ = String(o.type || o.protocol || "").toLowerCase();
    if (SYSTEM_OUTBOUND_TYPES.has(typ) || !o.server) continue;
    const tls = o.tls || {};
    const reality = tls.reality || {};
    const transport = o.transport || {};
    const ws = transport.type === "ws" ? transport : {};
    const grpc = transport.type === "grpc" ? transport : {};
    const http = transport.type === "http" || transport.type === "httpupgrade" ? transport : {};
    const profile = {
      name: o.tag || o.name || `${typ.toUpperCase()}-${o.server}`,
      protocol: typ === "ss" ? "shadowsocks" : typ,
      server: o.server,
      serverPort: o.server_port || 443,
      uuid: o.uuid || o.password || "",
      password: o.password || o.uuid || "",
      flow: o.flow || "",
      encryption: o.encryption || "none",
      network: transport.type || "tcp",
      path: ws.path || http.path || "",
      host: ws.headers?.Host || http.host || tls.server_name || "",
      serviceName: grpc.service_name || "",
      security: reality.enabled ? "reality" : tls.enabled ? "tls" : "none",
      tls: Boolean(tls.enabled),
      reality: Boolean(reality.enabled),
      sni: tls.server_name || "",
      fingerprint: tls.utls?.fingerprint || "chrome",
      publicKey: reality.public_key || "",
      shortId: Array.isArray(reality.short_id) ? reality.short_id[0] : reality.short_id || "",
      // Shadowsocks
      method: o.method || "",
      // Wireguard
      privateKey: o.private_key || "",
      localAddress: Array.isArray(o.local_address) ? o.local_address.join(",") : o.local_address || "",
      peers: o.peers || [],
      // Hysteria2 / TUIC
      auth: o.auth || o.password || "",
      obfs: o.obfs?.password || ""
    };
    profiles.push(profile);
  }
  if (profiles.length === 0) {
    throw new Error("\u0647\u06CC\u0686 \u0633\u0631\u0648\u0631 \u067E\u0631\u0648\u06A9\u0633\u06CC \u0642\u0627\u0628\u0644 \u0627\u0633\u062A\u0641\u0627\u062F\u0647\u200C\u0627\u06CC \u062F\u0631 \u0641\u0627\u06CC\u0644 Sing-box \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.");
  }
  return {
    type: "singbox",
    name: fileName.replace(/\.json$/i, "") || "Sing-box",
    profiles,
    parsed: data
  };
}

// src/parsers/wireguard_parser.js
function parseWireGuardConf(rawText, fileName = "WireGuard") {
  const text = String(rawText || "");
  const lines = text.split(/\r?\n/);
  let section = "";
  const iface = {};
  const peer = {};
  let customName = "";
  for (let line of lines) {
    line = line.trim();
    if (!line) continue;
    if (line.startsWith("#") || line.startsWith(";")) {
      const nameMatch = line.match(/^[#;]\s*name\s*=\s*(.+)$/i);
      if (nameMatch) {
        customName = nameMatch[1].trim();
      }
      continue;
    }
    if (line.startsWith("[") && line.endsWith("]")) {
      section = line.slice(1, -1).toLowerCase();
      continue;
    }
    const eqIdx = line.indexOf("=");
    if (eqIdx === -1) continue;
    const key = line.slice(0, eqIdx).trim().toLowerCase();
    const val = line.slice(eqIdx + 1).trim();
    if (section === "interface") {
      iface[key] = val;
    } else if (section === "peer") {
      peer[key] = val;
    }
  }
  if (!iface.privatekey && !peer.publickey) {
    throw new Error("\u0641\u0627\u06CC\u0644 \u0645\u0639\u062A\u0628\u0631 \u06A9\u0627\u0646\u0641\u06CC\u06AF WireGuard \u0646\u06CC\u0633\u062A (\u06A9\u0644\u06CC\u062F \u062E\u0635\u0648\u0635\u06CC \u06CC\u0627 \u0639\u0645\u0648\u0645\u06CC \u06CC\u0627\u0641\u062A \u0646\u0634\u062F).");
  }
  let server = "127.0.0.1";
  let port = 51820;
  if (peer.endpoint) {
    const lastColon = peer.endpoint.lastIndexOf(":");
    if (lastColon !== -1) {
      server = peer.endpoint.slice(0, lastColon).replace(/^\[/, "").replace(/\]$/, "");
      port = parseInt(peer.endpoint.slice(lastColon + 1), 10) || 51820;
    } else {
      server = peer.endpoint;
    }
  }
  const name = customName || fileName.replace(/\.conf$/i, "") || "WireGuard";
  const awg = {};
  if (iface.jc !== void 0) awg.jc = parseInt(iface.jc, 10);
  if (iface.jmin !== void 0) awg.jmin = parseInt(iface.jmin, 10);
  if (iface.jmax !== void 0) awg.jmax = parseInt(iface.jmax, 10);
  if (iface.s1 !== void 0) awg.s1 = parseInt(iface.s1, 10);
  if (iface.s2 !== void 0) awg.s2 = parseInt(iface.s2, 10);
  if (iface.h1 !== void 0) awg.h1 = parseInt(iface.h1, 10);
  if (iface.h2 !== void 0) awg.h2 = parseInt(iface.h2, 10);
  if (iface.h3 !== void 0) awg.h3 = parseInt(iface.h3, 10);
  if (iface.h4 !== void 0) awg.h4 = parseInt(iface.h4, 10);
  if (iface.i1 !== void 0) awg.i1 = iface.i1;
  const profile = {
    name,
    protocol: "wireguard",
    server,
    serverPort: port,
    secretKey: iface.privatekey || "",
    privateKey: iface.privatekey || "",
    publicKey: peer.publickey || "",
    presharedKey: peer.presharedkey || "",
    localAddress: iface.address || "10.0.0.2/32",
    mtu: parseInt(iface.mtu, 10) || 1420,
    dns: iface.dns || "",
    allowedIPs: peer.allowedips || "0.0.0.0/0, ::/0",
    persistentKeepalive: parseInt(peer.persistentkeepalive, 10) || 25,
    reserved: iface.reserved ? iface.reserved.split(",").map((n) => parseInt(n.trim(), 10)) : void 0,
    amneziaOptions: Object.keys(awg).length > 0 ? awg : void 0
  };
  return {
    type: "wireguard",
    name,
    profiles: [profile],
    parsed: profile
  };
}

// src/parsers/proxy_sanitizer.js
var CONTROL_CHARS_RE = /[\x00-\x1F\x7F-\x9F\u200B-\u200D\uFEFF\uFFFD]/g;
var BLOCKED_SERVERS = /* @__PURE__ */ new Set([
  "127.0.0.1",
  "0.0.0.0",
  "localhost",
  "::1",
  "t.me",
  "telegram.me",
  "github.com",
  "raw.githubusercontent.com",
  "google.com",
  "example.com"
]);
var VALID_SS_CIPHERS = /* @__PURE__ */ new Set([
  "aes-128-ctr",
  "aes-192-ctr",
  "aes-256-ctr",
  "aes-128-cfb",
  "aes-192-cfb",
  "aes-256-cfb",
  "aes-128-gcm",
  "aes-192-gcm",
  "aes-256-gcm",
  "aes-128-ccm",
  "aes-192-ccm",
  "aes-256-ccm",
  "aes-128-gcm-siv",
  "aes-256-gcm-siv",
  "chacha20-ietf",
  "chacha20",
  "xchacha20",
  "chacha20-ietf-poly1305",
  "xchacha20-ietf-poly1305",
  "chacha8-ietf-poly1305",
  "xchacha8-ietf-poly1305",
  "2022-blake3-aes-128-gcm",
  "2022-blake3-aes-256-gcm",
  "2022-blake3-chacha20-poly1305",
  "lea-128-gcm",
  "lea-192-gcm",
  "lea-256-gcm",
  "rabbit128-poly1305",
  "aegis-128l",
  "aegis-256",
  "aez-384",
  "deoxys-ii-256-128",
  "rc4-md5",
  "none",
  "dummy"
]);
var DEFAULT_WARP_PUBKEY = "bmXOC+F1FxEMF9dyiK2H5/1SUtzH0JuVo51h2wPfgyo=";
var DEFAULT_MASQUE_WARP_PUBKEY = "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEIaU7MToJm9NKp8YfGxR6r+/h4mcG7SxI8tsW8OR1A5tv/zCzVbCRRh2t87/kxnP6lAy0lkr7qYwu+ox+k3dr6w==";
function normalizeEcPrivateKey(privKeyStr) {
  if (!privKeyStr || typeof privKeyStr !== "string") return "";
  const clean = privKeyStr.trim();
  if (clean.startsWith("MIG")) {
    try {
      const buf = Buffer.from(clean, "base64");
      const marker = Buffer.from([42, 134, 72, 206, 61, 3, 1, 7]);
      const idx = buf.indexOf(marker);
      if (idx !== -1) {
        const octetIdx = buf.indexOf(4, idx + marker.length);
        if (octetIdx !== -1 && octetIdx + 2 < buf.length) {
          let offset = octetIdx + 1;
          let len = buf[offset++];
          if (len & 128) {
            const numBytes = len & 127;
            offset += numBytes;
          }
          const sec1Buf = buf.subarray(offset);
          if (sec1Buf.length > 0 && sec1Buf[0] === 48) {
            return sec1Buf.toString("base64");
          }
        }
      }
    } catch {
    }
  }
  return clean;
}
function removeControlChars(str) {
  if (typeof str !== "string") return String(str || "");
  return str.replace(CONTROL_CHARS_RE, "");
}
function isValidCurve25519Key(keyStr) {
  if (!keyStr || typeof keyStr !== "string") return false;
  try {
    const clean = keyStr.trim().replace(/-/g, "+").replace(/_/g, "/");
    const buf = base64DecodeSafe(clean);
    return buf.length === 32;
  } catch {
    return false;
  }
}
function isTrollString(str) {
  if (!str || typeof str !== "string") return false;
  return /دیکریپتور|کیر|کص|گایید|مادر|خواهر/i.test(str);
}
function isValidServerAddress(server) {
  if (!server || typeof server !== "string") return false;
  const s = server.trim();
  if (s.length < 3 || s.length > 253) return false;
  if (/[\u0600-\u06FF\s\\'"<>{}[\]|^`]/.test(s.replace(/^\[|\]$/g, ""))) return false;
  if (/[^\x21-\x7E]/.test(s)) return false;
  const lower = s.toLowerCase();
  if (BLOCKED_SERVERS.has(lower)) return false;
  if (/^(null|undefined|none|unknown|fake|test|example|dummy|localhost)$/i.test(lower)) return false;
  if (/دیکریپتور|کیر|کص|مادر|خواهر/i.test(lower)) return false;
  const cleanIp = s.startsWith("[") && s.endsWith("]") ? s.slice(1, -1) : s;
  const ipv4Match = /^(\d{1,3})\.(\d{1,3})\.(\d{1,3})\.(\d{1,3})$/.exec(cleanIp);
  if (ipv4Match) {
    for (let i2 = 1; i2 <= 4; i2++) {
      const octet = Number(ipv4Match[i2]);
      if (octet < 0 || octet > 255) return false;
    }
    if (cleanIp === "0.0.0.0" || cleanIp.startsWith("127.")) return false;
    return true;
  }
  if (cleanIp.includes(":")) {
    if (/^[0-9a-fA-F:]+$/.test(cleanIp) && (cleanIp.match(/:/g) || []).length >= 2) {
      if (cleanIp === "::" || cleanIp === "::1") return false;
      return true;
    }
    return false;
  }
  if (/^(?:[a-zA-Z0-9](?:[a-zA-Z0-9\-_]{0,61}[a-zA-Z0-9])?\.)+[a-zA-Z]{2,}$/.test(s)) {
    return true;
  }
  return false;
}
function isValidSniOrHost(sni) {
  if (!sni || typeof sni !== "string") return false;
  const s = sni.trim();
  if (s.length < 3 || s.length > 253) return false;
  if (/[\u0600-\u06FF\s\\'"<>{}[\]|^`]/.test(s)) return false;
  if (/[^\x21-\x7E]/.test(s)) return false;
  return isValidServerAddress(s);
}
function isValidUuid(uuid) {
  if (!uuid || typeof uuid !== "string") return false;
  const u = uuid.trim();
  if (/^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}(?::[0-9a-fA-F]{4})?$/i.test(u)) {
    return true;
  }
  if (/^[0-9a-fA-F]{32}(?::[0-9a-fA-F]{4})?$/i.test(u)) {
    return true;
  }
  return false;
}
var isValidUUID = isValidUuid;
function cleanProxyName(name, defaultProto = "Proxy") {
  if (!name || typeof name !== "string") {
    return defaultProto.toUpperCase();
  }
  let clean = removeControlChars(name).trim();
  clean = clean.replace(/(?:vless|vmess|trojan|ss|ssr|hysteria2|hy2|hysteria|wireguard|wg|tuic|snell|socks|http):\/\/[^\s]+/gi, "").trim();
  clean = clean.replace(/[:#\[\]\{\},&*?|<>=!%@\\]/g, " ").replace(/\s+/g, " ").trim();
  if (/دیکریپتور|کیرم|کص|گاییدم|مادرتو|خواهرتو/i.test(clean)) {
    clean = defaultProto.toUpperCase();
  }
  return clean || defaultProto.toUpperCase();
}
function healProxy(proxy) {
  if (!proxy || typeof proxy !== "object") return proxy;
  const p = { ...proxy };
  const vp = p.v2rayProfile ? { ...p.v2rayProfile } : null;
  const net = String(p.network || p.net || vp?.network || vp?.net || "tcp").toLowerCase().trim();
  if (p.flow || vp?.flow) {
    const rawFlow = String(p.flow || vp?.flow || "").toLowerCase().trim();
    if (net !== "tcp" || !rawFlow) {
      delete p.flow;
      if (vp) delete vp.flow;
    } else if (rawFlow.includes("vision")) {
      p.flow = "xtls-rprx-vision";
      if (vp) vp.flow = "xtls-rprx-vision";
    } else {
      delete p.flow;
      if (vp) delete vp.flow;
    }
  }
  if (p.path || vp?.path) {
    const rawPath = String(p.path || vp?.path || "").trim();
    if (rawPath) {
      const fixedPath = rawPath.replace(/%(?![\da-fA-F]{2})/g, "%25");
      p.path = fixedPath;
      if (vp) vp.path = fixedPath;
    }
  }
  const isTls = p.tls || p.security === "tls" || p.reality || p.security === "reality" || vp?.tls || vp?.security === "tls" || vp?.reality || vp?.security === "reality";
  const server = String(p.server || p.address || vp?.server || vp?.address || "").trim();
  if (isTls) {
    const currentSni = String(p.sni || p.servername || vp?.sni || vp?.servername || "").trim();
    if (!currentSni && isValidServerAddress(server) && !/^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(server)) {
      p.sni = server;
      p.servername = server;
      if (vp) {
        vp.sni = server;
        vp.servername = server;
      }
    }
  }
  if (net === "ws") {
    const currentPath = String(p.path || vp?.path || "").trim();
    if (!currentPath) {
      p.path = "/";
      if (vp) vp.path = "/";
    }
  }
  if (p.obfs || vp?.obfs) {
    const obfsPass = String(p.obfsPassword || p["obfs-password"] || p.obfs_password || vp?.obfsPassword || vp?.["obfs-password"] || vp?.obfs_password || "").trim();
    if (!obfsPass) {
      delete p.obfs;
      delete p.obfsPassword;
      delete p["obfs-password"];
      delete p.obfs_password;
      if (vp) {
        delete vp.obfs;
        delete vp.obfsPassword;
        delete vp["obfs-password"];
        delete vp.obfs_password;
      }
    }
  }
  try {
    const rawPort = p.serverPort || p.port || vp?.serverPort || vp?.port || 443;
    const parsedPort = parseInt(rawPort, 10);
    const validPort = !isNaN(parsedPort) && parsedPort >= 1 && parsedPort <= 65535 ? parsedPort : 443;
    p.serverPort = validPort;
    p.port = validPort;
    if (vp) {
      vp.serverPort = validPort;
      vp.port = validPort;
    }
  } catch {
    p.serverPort = 443;
    p.port = 443;
  }
  if (isTls) {
    if (!p.fingerprint && !p["client-fingerprint"] && !p.fp && (!vp || !vp.fingerprint && !vp.fp)) {
      p.fingerprint = "chrome";
      if (vp) vp.fingerprint = "chrome";
    }
  }
  const proto = (p.protocol || p.type || vp?.protocol || vp?.type || "").toLowerCase();
  if (proto === "vmess") {
    if (p.alterId === void 0 && vp?.alterId === void 0) {
      p.alterId = 0;
      if (vp) vp.alterId = 0;
    }
  }
  if (vp) p.v2rayProfile = vp;
  return p;
}
function getConnectionFingerprint(p) {
  if (!p) return "";
  const vp = p.v2rayProfile || p;
  const proto = String(vp.protocol || vp.type || p.protocol || p.type || "").toLowerCase().trim();
  const server = String(vp.server || vp.address || vp.add || p.server || p.address || "").toLowerCase().trim();
  const port = parseInt(vp.serverPort || vp.port || p.serverPort || p.port || 0, 10);
  const net = String(vp.network || vp.net || p.network || "tcp").toLowerCase().trim();
  const critical = {
    proto,
    server,
    port,
    net
  };
  const auth = String(vp.uuid || vp.password || vp.privateKey || vp.secretKey || vp.psk || p.uuid || p.password || p.privateKey || "").trim();
  if (auth) critical.auth = auth;
  const cipher = String(vp.cipher || vp.method || p.cipher || p.method || "").toLowerCase().trim();
  if (cipher) critical.cipher = cipher;
  const flow = String(vp.flow || p.flow || "").toLowerCase().trim();
  if (flow && net === "tcp") critical.flow = flow;
  if (proto === "vmess") {
    critical.alterId = parseInt(vp.alterId ?? vp.aid ?? p.alterId ?? 0, 10);
  }
  const sni = String(vp.sni || vp.host || vp.servername || p.sni || p.host || p.servername || "").toLowerCase().trim();
  if (sni) critical.sni = sni;
  const pbk = String(vp.publicKey || p.publicKey || vp["reality-opts"]?.["public-key"] || p["reality-opts"]?.["public-key"] || "").trim();
  if (pbk) critical.pbk = pbk;
  const sid = String(vp.shortId || p.shortId || vp["reality-opts"]?.["short-id"] || p["reality-opts"]?.["short-id"] || "").trim();
  if (sid) critical.sid = sid;
  const path = String(vp.path || p.path || "").trim();
  if (path) critical.path = path;
  const serviceName = String(vp.serviceName || p.serviceName || "").trim();
  if (serviceName) critical.serviceName = serviceName;
  const obfs = String(vp.obfs || p.obfs || "").trim();
  if (obfs) critical.obfs = obfs;
  const obfsPassword = String(vp.obfsPassword || p.obfsPassword || "").trim();
  if (obfsPassword) critical.obfsPassword = obfsPassword;
  if (proto === "wireguard" || proto === "wg") {
    const peerPub = String(vp.peerPublicKey || p.peerPublicKey || vp.publicKey || p.publicKey || "").trim();
    if (peerPub) critical.peerPub = peerPub;
    if (p.reserved || vp.reserved) {
      critical.reserved = String(p.reserved || vp.reserved);
    }
  }
  if (proto === "masque") {
    const pubKey = String(vp.publicKey || p.publicKey || vp["public-key"] || p["public-key"] || "").trim();
    if (pubKey) critical.pubKey = pubKey;
    const privKey = String(vp.privateKey || p.privateKey || vp["private-key"] || p["private-key"] || "").trim();
    if (privKey) critical.privKey = privKey;
  }
  if (proto === "anytls") {
    critical.auth = String(vp.password || p.password || "").trim();
    const sni2 = String(vp.sni || p.sni || "").trim().toLowerCase();
    if (sni2) critical.sni = sni2;
  }
  const keys = Object.keys(critical).sort();
  const sortedObj = {};
  for (const k of keys) sortedObj[k] = critical[k];
  return JSON.stringify(sortedObj);
}
function unpackV2rayJsonProfile(p) {
  if (!p || typeof p !== "object") return p;
  const clone = { ...p };
  const vp = p.v2rayProfile || p.profile || p;
  const rawJson = vp.v2rayJson || vp.configJson || p.v2rayJson;
  if (rawJson) {
    let vj = null;
    try {
      vj = typeof rawJson === "string" ? JSON.parse(rawJson) : rawJson;
    } catch (e) {
    }
    if (vj && typeof vj === "object") {
      const outbounds = Array.isArray(vj.outbounds) ? vj.outbounds : [];
      const outbound = outbounds.find((o) => o.tag === "proxy" || ["trojan", "vless", "vmess", "shadowsocks", "socks"].includes(o.protocol)) || outbounds[0];
      if (outbound) {
        const proto = (outbound.protocol || "").toLowerCase();
        if (proto) {
          clone.protocol = proto;
          clone.type = proto;
        }
        const settings = outbound.settings || {};
        if (Array.isArray(settings.servers) && settings.servers.length > 0) {
          const s = settings.servers[0];
          if (s.address) clone.server = s.address;
          if (s.port) clone.serverPort = s.port;
          if (s.password) clone.password = s.password;
          if (s.method || s.cipher) clone.cipher = s.method || s.cipher;
        }
        if (Array.isArray(settings.vnext) && settings.vnext.length > 0) {
          const vn = settings.vnext[0];
          if (vn.address) clone.server = vn.address;
          if (vn.port) clone.serverPort = vn.port;
          if (Array.isArray(vn.users) && vn.users.length > 0) {
            const u = vn.users[0];
            const uuid = u.id || u.uuid || "";
            if (uuid) clone.uuid = uuid;
            if (u.alterId !== void 0) clone.alterId = u.alterId;
            if (u.flow) clone.flow = u.flow;
            if (u.encryption) clone.cipher = u.encryption;
          }
        }
        const ss = outbound.streamSettings;
        if (ss) {
          if (ss.network) clone.network = ss.network;
          if (ss.security) {
            clone.security = ss.security;
            if (ss.security === "tls") clone.tls = true;
            else if (ss.security === "reality") {
              clone.tls = true;
              clone.reality = true;
            }
          }
          if (ss.tlsSettings) {
            if (ss.tlsSettings.serverName) clone.sni = ss.tlsSettings.serverName;
            if (ss.tlsSettings.fingerprint) clone.fingerprint = ss.tlsSettings.fingerprint;
            if (ss.tlsSettings.alpn) clone.alpn = ss.tlsSettings.alpn;
          }
          if (ss.realitySettings) {
            if (ss.realitySettings.serverName) clone.sni = ss.realitySettings.serverName;
            if (ss.realitySettings.publicKey) clone.publicKey = ss.realitySettings.publicKey;
            if (ss.realitySettings.shortId) clone.shortId = ss.realitySettings.shortId;
            if (ss.realitySettings.fingerprint) clone.fingerprint = ss.realitySettings.fingerprint;
          }
          if (ss.wsSettings) {
            if (ss.wsSettings.path) clone.path = ss.wsSettings.path;
            const host = ss.wsSettings.headers?.Host || ss.wsSettings.host;
            if (host) clone.host = host;
          }
          if (ss.grpcSettings) {
            if (ss.grpcSettings.serviceName) clone.serviceName = ss.grpcSettings.serviceName;
          }
          if (ss.httpSettings) {
            if (ss.httpSettings.path) clone.path = ss.httpSettings.path;
            if (ss.httpSettings.host) clone.host = ss.httpSettings.host;
          }
        }
      }
    }
  }
  if (p.v2rayProfile || p.profile) {
    const srv = String(vp.server || p.server || (p.address && p.address.includes(":") ? p.address.split(":")[0] : p.address) || "").trim();
    if (srv) clone.server = srv;
    const rawPort = vp.serverPort || vp.port || p.serverPort || p.port || (p.address && p.address.includes(":") ? p.address.split(":")[1] : 443);
    const parsedPort = parseInt(rawPort, 10);
    if (!isNaN(parsedPort) && parsedPort > 0) clone.serverPort = parsedPort;
    if (vp.password && !clone.password) clone.password = String(vp.password).trim();
    if (vp.uuid && !clone.uuid) clone.uuid = String(vp.uuid).trim();
    if (!clone.uuid && clone.password && isValidUUID(clone.password)) clone.uuid = clone.password;
    if (vp.network) clone.network = String(vp.network).toLowerCase().trim();
    if (vp.security) {
      clone.security = String(vp.security).toLowerCase().trim();
      if (clone.security === "tls") clone.tls = true;
      if (clone.security === "reality") {
        clone.tls = true;
        clone.reality = true;
      }
    }
    if (vp.sni || vp.serverName) clone.sni = String(vp.sni || vp.serverName).trim();
    if (vp.host) clone.host = String(vp.host).trim();
    if (vp.path) clone.path = String(vp.path).trim();
    if (vp.alpn) clone.alpn = vp.alpn;
    if (vp.fingerPrint || vp.fingerprint || vp.fp) clone.fingerprint = String(vp.fingerPrint || vp.fingerprint || vp.fp).trim();
    if (vp.publicKey || vp.pbk) clone.publicKey = String(vp.publicKey || vp.pbk).trim();
    if (vp.shortId || vp.sid) clone.shortId = String(vp.shortId || vp.sid).trim();
    if (vp.spiderX || vp.spx) clone.spiderX = String(vp.spiderX || vp.spx).trim();
    if (vp.flow) clone.flow = String(vp.flow).trim();
    if (vp.method || vp.cipher || vp.encryption) clone.cipher = String(vp.method || vp.cipher || vp.encryption).trim();
    if (vp.alterId !== void 0) clone.alterId = parseInt(vp.alterId, 10) || 0;
    const curProto = String(clone.protocol || clone.type || p.protocol || p.type || "").toLowerCase().trim();
    if (!curProto || ["v2ray", "v2ray_uri", "proxy", "custom", "generic", "raw", "unknown"].includes(curProto)) {
      const ct = vp.configType != null ? Number(vp.configType) : null;
      let inferred = "";
      if (ct === 6) {
        if (clone.publicKey || clone.reality || clone.security === "reality") inferred = "vless";
        else if (clone.password && !isValidUUID(clone.password)) inferred = "trojan";
        else inferred = "vless";
      } else if (ct === 5) {
        if (clone.uuid || clone.password && isValidUUID(clone.password)) {
          if (clone.alterId && clone.alterId > 0) inferred = "vmess";
          else inferred = "vless";
        } else if (clone.password && !isValidUUID(clone.password)) {
          inferred = "trojan";
        } else {
          inferred = "vless";
        }
      } else if (ct === 4) {
        inferred = "socks5";
      } else if (ct === 3) {
        inferred = "shadowsocks";
      } else if (ct === 1 || ct === 2) {
        inferred = "vmess";
      }
      if (!inferred) {
        if (clone.publicKey || clone.reality || clone.flow) inferred = "vless";
        else if (clone.alterId !== void 0 && clone.alterId > 0) inferred = "vmess";
        else if (clone.cipher && (clone.password || vp.password)) inferred = "shadowsocks";
        else if (clone.uuid) inferred = "vless";
        else if (clone.password) inferred = isValidUUID(clone.password) ? "vless" : "trojan";
        else inferred = "vless";
      }
      clone.protocol = inferred;
      clone.type = inferred;
    }
  }
  if (clone.v2rayProfile) {
    clone.v2rayProfile = { ...clone.v2rayProfile, ...clone };
  }
  return clone;
}
function validateAndSanitizeProxy(rawP) {
  if (!rawP || typeof rawP !== "object") return null;
  if (rawP.protocol === "note" || rawP.server === "ehi-locked" || rawP.isLocked && (!rawP.server || rawP.server === "ehi-locked")) {
    return null;
  }
  const p = unpackV2rayJsonProfile(rawP);
  const vp = p.v2rayProfile || p;
  let proto = String(vp.protocol || vp.type || p.protocol || p.type || "").toLowerCase().trim();
  const GENERIC_PROTOS = /* @__PURE__ */ new Set(["", "proxy", "v2ray", "v2ray_uri", "generic", "custom", "raw", "unknown"]);
  if (GENERIC_PROTOS.has(proto)) {
    if (vp.configType != null) {
      const ct = Number(vp.configType);
      if (ct === 6) proto = "trojan";
      else if (ct === 5) {
        if (vp.password && !isValidUUID(vp.password) && !vp.reality && !vp.publicKey) {
          proto = "trojan";
        } else {
          proto = "vless";
        }
      } else if (ct === 4) proto = "socks5";
      else if (ct === 3) proto = "shadowsocks";
      else if (ct === 2 || ct === 1) proto = "vmess";
    }
    if (GENERIC_PROTOS.has(proto)) {
      if (vp.reality || vp.security === "reality" || vp.flow || vp.publicKey) {
        proto = "vless";
      } else if (vp.alterId !== void 0 || vp.alter_id !== void 0) {
        proto = "vmess";
      } else if (vp.password && !vp.uuid && !vp.cipher) {
        proto = "trojan";
      } else if (vp.cipher && (vp.password || vp.secret)) {
        proto = "shadowsocks";
      } else if (vp.uuid && isValidUUID(vp.uuid)) {
        proto = "vless";
      } else {
        proto = "vless";
      }
    }
  }
  const server = String(vp.server || vp.address || vp.add || p.server || p.address || "").trim();
  let port = parseInt(vp.serverPort || vp.port || p.serverPort || p.port || 0, 10);
  if (!server || isNaN(port) || port < 1 || port > 65535) {
    return null;
  }
  if (!isValidServerAddress(server)) {
    return null;
  }
  const sanitized = { ...p };
  sanitized.protocol = proto;
  sanitized.type = proto;
  const cleanServer = server.replace(/^\[|\]$/g, "");
  sanitized.server = cleanServer;
  sanitized.serverPort = port;
  sanitized.name = cleanProxyName(p.name || vp.remarks || p.remarks, proto || "Proxy");
  if (p.v2rayProfile) {
    sanitized.v2rayProfile = { ...p.v2rayProfile };
    if (!sanitized.uuid && vp.uuid) sanitized.uuid = vp.uuid;
    if (!sanitized.password && vp.password) sanitized.password = vp.password;
    if (!sanitized.network && vp.network) sanitized.network = vp.network;
    if (!sanitized.security && vp.security) sanitized.security = vp.security;
    if (!sanitized.sni && vp.sni) sanitized.sni = vp.sni;
    if (!sanitized.path && vp.path) sanitized.path = vp.path;
    if (!sanitized.host && vp.host) sanitized.host = vp.host;
    if (!sanitized.publicKey && vp.publicKey) sanitized.publicKey = vp.publicKey;
    if (!sanitized.shortId && vp.shortId) sanitized.shortId = vp.shortId;
    if (!sanitized.spiderX && vp.spiderX) sanitized.spiderX = vp.spiderX;
    if (!sanitized.flow && vp.flow) sanitized.flow = vp.flow;
    if (!sanitized.cipher && vp.cipher) sanitized.cipher = vp.cipher;
    if (!sanitized.method && vp.method) sanitized.method = vp.method;
    if (!sanitized.serviceName && vp.serviceName) sanitized.serviceName = vp.serviceName;
    if (!sanitized.alpn && vp.alpn) sanitized.alpn = vp.alpn;
    if (!sanitized.fingerprint && vp.fingerprint) sanitized.fingerprint = vp.fingerprint;
  }
  const healed = healProxy(sanitized);
  Object.assign(sanitized, healed);
  if (sanitized.sni) {
    sanitized.sni = sanitized.sni.trim().replace(/^\[|\]$/g, "");
    if (!isValidSniOrHost(sanitized.sni) || sanitized.sni.includes(":") || /^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(sanitized.sni)) {
      sanitized.sni = "";
    }
  }
  if (sanitized.host) {
    sanitized.host = sanitized.host.trim().replace(/^\[|\]$/g, "");
    if (!isValidSniOrHost(sanitized.host)) {
      sanitized.host = "";
    }
  }
  const isTls = sanitized.tls || sanitized.security === "tls" || sanitized.reality || sanitized.security === "reality";
  if (isTls && (!sanitized.sni || !sanitized.sni.trim())) {
    if (isValidServerAddress(sanitized.server) && !/^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(sanitized.server) && !sanitized.server.includes(":")) {
      sanitized.sni = sanitized.server;
      sanitized.servername = sanitized.server;
    }
  }
  if (isTrollString(sanitized.password) || isTrollString(sanitized.username) || isTrollString(sanitized.user) || isTrollString(sanitized.uuid)) {
    return null;
  }
  switch (proto) {
    case "ssh": {
      sanitized.protocol = "ssh";
      if (!sanitized.server || !isValidServerAddress(sanitized.server)) return null;
      if (!sanitized.username && !sanitized.user) return null;
      sanitized.username = String(sanitized.username || sanitized.user || "").trim();
      sanitized.password = String(sanitized.password || sanitized.pass || "").trim();
      break;
    }
    case "vless": {
      const uuid = String(sanitized.uuid || sanitized.password || "").trim();
      if (!uuid || !isValidUuid(uuid)) return null;
      sanitized.uuid = uuid;
      if (sanitized.reality || sanitized.security === "reality") {
        const pbk = String(sanitized.publicKey || sanitized["reality-opts"]?.["public-key"] || "").trim();
        if (pbk && isValidCurve25519Key(pbk)) {
          sanitized.publicKey = pbk;
          sanitized.reality = true;
          sanitized.security = "reality";
          let sid = String(sanitized.shortId || sanitized["reality-opts"]?.["short-id"] || "").trim();
          if (sid && /^[0-9a-fA-F]+$/.test(sid) && sid.length <= 16) {
            if (sid.length % 2 !== 0) {
              sid = "0" + sid;
            }
            sanitized.shortId = sid;
          } else {
            sanitized.shortId = "";
          }
          if (sanitized["reality-opts"]) {
            sanitized["reality-opts"]["short-id"] = sanitized.shortId;
          }
        } else {
          sanitized.reality = false;
          sanitized.security = "tls";
          sanitized.tls = true;
        }
      }
      break;
    }
    case "vmess": {
      const uuid = String(sanitized.uuid || sanitized.password || sanitized.id || "").trim();
      if (!uuid || !isValidUuid(uuid)) return null;
      sanitized.uuid = uuid;
      sanitized.security = sanitized.security || sanitized.scy || "auto";
      sanitized.alterId = parseInt(sanitized.alterId ?? sanitized.aid ?? 0, 10);
      break;
    }
    case "trojan": {
      if (!sanitized.password && sanitized.uuid) {
        sanitized.password = sanitized.uuid;
      }
      const pass = String(sanitized.password || "").trim();
      if (!pass) return null;
      sanitized.password = pass;
      break;
    }
    case "shadowsocks":
    case "ss": {
      sanitized.protocol = "shadowsocks";
      if (!sanitized.password && (sanitized.secret || sanitized.psk)) {
        sanitized.password = sanitized.secret || sanitized.psk;
      }
      const pass = String(sanitized.password || "").trim();
      if (!pass) return null;
      sanitized.password = pass;
      let cipher = String(sanitized.cipher || sanitized.method || "aes-128-gcm").toLowerCase().trim();
      if (cipher === "chacha20") {
        cipher = "chacha20-ietf-poly1305";
      }
      if (!VALID_SS_CIPHERS.has(cipher)) {
        sanitized.method = "aes-128-gcm";
      } else {
        sanitized.method = cipher;
      }
      break;
    }
    case "shadowsocksr":
    case "ssr": {
      sanitized.protocol = "shadowsocksr";
      const pass = String(sanitized.password || "").trim();
      if (!pass) return null;
      sanitized.password = pass;
      sanitized.ssrProtocol = sanitized.ssrProtocol || sanitized.protocolParam || "origin";
      sanitized.obfs = sanitized.obfs || "plain";
      break;
    }
    case "hysteria2":
    case "hy2": {
      sanitized.protocol = "hysteria2";
      const pass = String(sanitized.password || "").trim();
      if (!pass) return null;
      sanitized.password = pass;
      break;
    }
    case "hysteria": {
      const auth = String(sanitized.auth_str || sanitized.auth || sanitized.password || "").trim();
      if (!auth) return null;
      sanitized.auth_str = auth;
      break;
    }
    case "wireguard":
    case "wg": {
      sanitized.protocol = "wireguard";
      const privKey = String(sanitized.privateKey || sanitized.secretKey || sanitized["private-key"] || "").trim();
      if (!privKey || !isValidCurve25519Key(privKey)) return null;
      sanitized.privateKey = privKey;
      let pubKey = String(sanitized.publicKey || sanitized["public-key"] || "").trim();
      if (!pubKey || !isValidCurve25519Key(pubKey)) {
        pubKey = DEFAULT_WARP_PUBKEY;
      }
      sanitized.publicKey = pubKey;
      sanitized.localAddress = sanitized.localAddress || sanitized.ip || "172.16.0.2/32";
      sanitized.mtu = parseInt(sanitized.mtu || 1420, 10);
      if (sanitized.reserved) {
        if (typeof sanitized.reserved === "string") {
          const parts = sanitized.reserved.split(",").map((x2) => parseInt(x2.trim(), 10)).filter((n) => !isNaN(n));
          if (parts.length > 0) sanitized.reserved = parts;
        } else if (!Array.isArray(sanitized.reserved)) {
          sanitized.reserved = void 0;
        }
      }
      if (sanitized.keepalive || sanitized.persistentKeepalive || sanitized["persistent-keepalive"]) {
        sanitized.keepalive = parseInt(sanitized.keepalive || sanitized.persistentKeepalive || sanitized["persistent-keepalive"], 10) || 25;
      }
      if (sanitized.amneziaOptions || sanitized.awg || sanitized["amnezia-wg-option"]) {
        sanitized.amneziaOptions = sanitized.amneziaOptions || sanitized.awg || sanitized["amnezia-wg-option"];
      } else if (sanitized.jc !== void 0 || sanitized.jmin !== void 0 || sanitized.jmax !== void 0) {
        sanitized.amneziaOptions = {
          jc: sanitized.jc,
          jmin: sanitized.jmin,
          jmax: sanitized.jmax,
          s1: sanitized.s1,
          s2: sanitized.s2,
          h1: sanitized.h1,
          h2: sanitized.h2,
          h3: sanitized.h3,
          h4: sanitized.h4,
          i1: sanitized.i1
        };
      }
      break;
    }
    case "openvpn": {
      sanitized.protocol = "openvpn";
      if (!sanitized.server) return null;
      const hasUserPass = Boolean(sanitized.username && sanitized.password);
      const hasCertKey = Boolean(sanitized.cert && sanitized.key);
      if (!hasUserPass && !hasCertKey) {
        return null;
      }
      if (!hasCertKey) {
        delete sanitized.cert;
        delete sanitized.key;
      }
      break;
    }
    case "tuic": {
      const uuid = String(sanitized.uuid || "").trim();
      const pass = String(sanitized.password || "").trim();
      if (!uuid || !pass) return null;
      sanitized.uuid = uuid;
      sanitized.password = pass;
      break;
    }
    case "snell": {
      const psk = String(sanitized.psk || sanitized.password || "").trim();
      if (!psk) return null;
      sanitized.psk = psk;
      const ver = parseInt(sanitized.version, 10);
      if (ver === 6) {
        if (psk.length < 12 || psk.length > 255) {
          return null;
        }
        delete sanitized.obfs;
        delete sanitized.obfsOpts;
        delete sanitized["obfs-opts"];
        delete sanitized["obfs-mode"];
        if (sanitized.mode && !["default", "unshaped", "unsafe-raw"].includes(sanitized.mode)) {
          sanitized.mode = "default";
        }
      }
      break;
    }
    case "anytls": {
      const pass = String(sanitized.password || "").trim();
      if (!pass) return null;
      sanitized.password = pass;
      sanitized.tls = true;
      sanitized.sni = sanitized.sni || sanitized.server;
      sanitized.fingerprint = sanitized.fingerprint || "chrome";
      sanitized.skipCertVerify = Boolean(sanitized.skipCertVerify || sanitized.insecure);
      sanitized.insecure = sanitized.skipCertVerify;
      sanitized.alpn = Array.isArray(sanitized.alpn) ? sanitized.alpn : sanitized.alpn ? [sanitized.alpn] : ["h2", "http/1.1"];
      sanitized.idleSessionCheckInterval = sanitized.idleSessionCheckInterval || "30s";
      sanitized.idleSessionTimeout = sanitized.idleSessionTimeout || "30s";
      sanitized.minIdleSession = parseInt(sanitized.minIdleSession || 0, 10);
      sanitized.clientMetadata = sanitized.clientMetadata || "";
      break;
    }
    case "naive": {
      const pass = String(sanitized.password || "").trim();
      if (!pass) return null;
      sanitized.username = String(sanitized.username || sanitized.user || "").trim();
      sanitized.password = pass;
      sanitized.tls = true;
      sanitized.sni = sanitized.sni || sanitized.server;
      break;
    }
    case "tailcat":
    case "tailscale": {
      sanitized.serverPublicKey = sanitized.serverPublicKey || sanitized["server-public-key"] || "";
      sanitized.serverDiscoKey = sanitized.serverDiscoKey || sanitized["server-disco-key"] || "";
      break;
    }
    case "masque": {
      sanitized.protocol = "masque";
      const rawPrivKey = String(sanitized.privateKey || sanitized["private-key"] || "").trim();
      if (!rawPrivKey) return null;
      sanitized.privateKey = normalizeEcPrivateKey(rawPrivKey);
      let pubKey = String(sanitized.publicKey || sanitized["public-key"] || "").trim();
      if (!pubKey) {
        pubKey = DEFAULT_MASQUE_WARP_PUBKEY;
      }
      sanitized.publicKey = pubKey;
      sanitized.network = sanitized.network || "h2";
      sanitized.sni = sanitized.sni || "consumer-masque.cloudflareclient.com";
      sanitized.ip = sanitized.ip || "172.16.0.2";
      sanitized.udp = sanitized.udp !== void 0 ? Boolean(sanitized.udp) : true;
      sanitized.remoteDnsResolve = sanitized.remoteDnsResolve !== void 0 ? Boolean(sanitized.remoteDnsResolve) : true;
      if (sanitized.dns) {
        sanitized.dns = Array.isArray(sanitized.dns) ? sanitized.dns : typeof sanitized.dns === "string" ? [sanitized.dns] : ["1.1.1.1", "1.0.0.1"];
      } else {
        sanitized.dns = ["1.1.1.1", "1.0.0.1"];
      }
      break;
    }
    case "socks":
    case "socks5":
      break;
    case "http":
    case "https": {
      sanitized.protocol = "http";
      sanitized.type = "http";
      const s = String(sanitized.server || "").toLowerCase().trim();
      const isIp = /^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(s) || s.includes(":");
      const isStandardWebPort = sanitized.serverPort === 80 || sanitized.serverPort === 443;
      const hasAuth = Boolean(sanitized.username || sanitized.password);
      const NON_PROXY_HTTP_DOMAINS = /^(?:.*\.)?(?:google\.[a-z.]+|googleusercontent\.com|googleapis\.com|gstatic\.com|apple\.com|icloud\.com|t\.me|telegram\.[a-z.]+|github\.com|githubusercontent\.com|gitlab\.com|workers\.dev|pages\.dev|cloudflare\.com|youtube\.com|youtu\.be|twitter\.com|x\.com|instagram\.com|facebook\.com|wikipedia\.org|openai\.com|chat\.openai\.com|zoom\.us|speedtest\.net|speedtest\.[a-z.]+|ac\.ir|gov\.ir|org\.ir|ir|blogstar\.net|telewebion\.com|digikala\.com|snapp\.ir|rubika\.ir|bale\.ai|eitaa\.com|aparat\.com)$/i;
      if (NON_PROXY_HTTP_DOMAINS.test(s)) {
        return null;
      }
      if (!isIp && isStandardWebPort && !hasAuth) {
        return null;
      }
      break;
    }
    default:
      break;
  }
  return sanitized;
}
function filterAndDeduplicateProxiesWithStats(proxiesList, options = {}) {
  if (!Array.isArray(proxiesList)) {
    return {
      proxies: [],
      stats: { total: 0, valid: 0, rejected: 0, duplicates: 0, protoCounts: {}, filterDuplicates: true, filterBroken: true }
    };
  }
  const filterDuplicates = options.filterDuplicates !== false;
  const filterBroken = options.filterBroken !== false;
  const validProxies = [];
  const seenFingerprints = /* @__PURE__ */ new Set();
  let rejected = 0;
  let duplicates = 0;
  const protoCounts = {};
  for (const p of proxiesList) {
    const sanitized = validateAndSanitizeProxy(p);
    let finalProxy = sanitized;
    if (!finalProxy) {
      if (filterBroken) {
        rejected++;
        continue;
      } else {
        const vp = p?.v2rayProfile || p || {};
        let rawProto = String(vp.protocol || p?.protocol || "").toLowerCase().trim();
        if (!rawProto || rawProto === "v2ray" || rawProto === "proxy" || rawProto === "custom" || rawProto === "raw" || rawProto === "unknown") {
          if (vp.configType === 3 || vp.cipher) rawProto = "shadowsocks";
          else if (vp.configType === 4) rawProto = "socks5";
          else if (vp.configType === 6) rawProto = "trojan";
          else if (vp.configType === 1 || vp.configType === 2 || vp.alterId !== void 0) rawProto = "vmess";
          else if (vp.reality || vp.security === "reality" || vp.publicKey || vp.uuid) rawProto = "vless";
          else if (vp.password && !vp.uuid) rawProto = "trojan";
          else rawProto = "vless";
        }
        finalProxy = {
          ...p,
          protocol: rawProto,
          type: rawProto,
          server: String(vp.server || vp.address || p?.server || "127.0.0.1").trim().replace(/^\[|\]$/g, ""),
          serverPort: parseInt(vp.serverPort || vp.port || p?.serverPort || p?.port || 443, 10) || 443,
          uuid: String(vp.uuid || vp.password || p?.uuid || p?.password || "").trim(),
          password: String(vp.password || vp.uuid || p?.password || p?.uuid || "").trim(),
          name: cleanProxyName(p?.name || vp.remarks || p?.remarks, "Raw-Proxy")
        };
      }
    }
    const fp = getConnectionFingerprint(finalProxy);
    if (filterDuplicates && seenFingerprints.has(fp)) {
      duplicates++;
      continue;
    }
    seenFingerprints.add(fp);
    let pr = (finalProxy.protocol || finalProxy.type || "Proxy").toUpperCase();
    if (!pr || pr === "PROXY" || pr === "RAW-PROXY" || pr === "GENERIC" || pr === "V2RAY" || pr === "V2RAY_URI" || pr === "CUSTOM" || pr === "UNKNOWN") {
      if (finalProxy.uuid || finalProxy.reality || finalProxy.publicKey) pr = "VLESS";
      else if (finalProxy.alterId !== void 0 && finalProxy.alterId > 0) pr = "VMESS";
      else if (finalProxy.password && !finalProxy.cipher) pr = "TROJAN";
      else if (finalProxy.cipher) pr = "SHADOWSOCKS";
      else pr = "VLESS";
    }
    protoCounts[pr] = (protoCounts[pr] || 0) + 1;
    validProxies.push(finalProxy);
  }
  const nameCounts = /* @__PURE__ */ new Map();
  for (const p of validProxies) {
    const baseName = p.name || `${(p.protocol || "Proxy").toUpperCase()}-${p.server}`;
    const count = nameCounts.get(baseName) || 0;
    if (count === 0) {
      nameCounts.set(baseName, 1);
      p.name = baseName;
    } else {
      nameCounts.set(baseName, count + 1);
      p.name = `${baseName}-${count + 1}`;
    }
  }
  return {
    proxies: validProxies,
    stats: {
      total: proxiesList.length,
      valid: validProxies.length,
      rejected,
      duplicates,
      protoCounts,
      filterDuplicates,
      filterBroken
    }
  };
}
function filterAndDeduplicateProxies(proxiesList, options = {}) {
  return filterAndDeduplicateProxiesWithStats(proxiesList, options).proxies;
}

// src/parsers/subscription_parser.js
var SCHEMES = [
  "vless",
  "vmess",
  "trojan",
  "ss",
  "ssr",
  "hysteria2",
  "hy2",
  "hysteria",
  "wireguard",
  "wg",
  "masque",
  "tuic",
  "snell",
  "shadowtls",
  "anytls",
  "ssh",
  "socks5",
  "socks",
  "http",
  "https",
  "vpn",
  "naive",
  "tailcat",
  "dns",
  "nm-dns",
  "nm-vless",
  "slipnet-enc",
  "slipnet",
  "slipstream",
  "dnstt",
  "dnst",
  "dnstunnel",
  "vaydns",
  "stormdns",
  "cottendns",
  "masterdns",
  "masterdnsvpn",
  "noizdns",
  "slowdns",
  "ssh-dns",
  "dns-ssh",
  "ssh-over-dns",
  "whitedns"
];
var DNS_PROTOCOLS = /* @__PURE__ */ new Set([
  "dns",
  "nm-dns",
  "nm-vless",
  "slipnet-enc",
  "slipnet",
  "slipstream",
  "dnstt",
  "dnst",
  "dnstunnel",
  "vaydns",
  "stormdns",
  "cottendns",
  "masterdns",
  "masterdnsvpn",
  "noizdns",
  "slowdns",
  "ssh-dns",
  "dns-ssh",
  "ssh-over-dns",
  "whitedns"
]);
function isDnsProtocol(protoOrLink) {
  if (!protoOrLink) return false;
  const str = String(protoOrLink).toLowerCase().trim();
  for (const dp of DNS_PROTOCOLS) {
    if (str === dp || str.startsWith(`${dp}://`) || str.startsWith(`${dp}%3a`)) {
      return true;
    }
  }
  return false;
}
function normalizeSubscriptionUrl(rawUrl) {
  if (!rawUrl || typeof rawUrl !== "string") return rawUrl;
  let clean = rawUrl.trim();
  clean = clean.replace(/["',;\)\]\}]+$/, "");
  if (clean.includes("|")) {
    clean = clean.split("|")[0].trim();
  }
  const ghMatch = clean.match(/^https?:\/\/github\.com\/([^\/]+)\/([^\/]+)\/(?:blob|raw)(?:\/refs\/heads)?\/([^\/]+)\/(.+)$/i);
  if (ghMatch) {
    const owner = ghMatch[1];
    const repo = ghMatch[2];
    const branch = ghMatch[3];
    let filePath = ghMatch[4];
    if (filePath.includes("%2F")) {
      filePath = filePath.replace(/%2F/g, "/");
    }
    clean = `https://raw.githubusercontent.com/${owner}/${repo}/${branch}/${filePath}`;
  }
  if (clean.includes("raw.githubusercontent.com") && clean.includes("%2F")) {
    clean = clean.replace(/%2F/g, "/");
  }
  return clean;
}
var PROXY_SCHEMES_FOR_SPLIT = SCHEMES.filter((s) => s !== "http" && s !== "https");
var PROXY_SCHEMES_PATTERN = PROXY_SCHEMES_FOR_SPLIT.slice().sort((a, b) => b.length - a.length).join("|");
var URI_BOUNDARY_REGEX = new RegExp(
  `(?:(?:${PROXY_SCHEMES_PATTERN})(?::\\/\\/|%3[aA]\\/\\/|%3[aA]%2[fF]%2[fF])|https?:\\/\\/)`,
  "gi"
);
var SCHEMES_REPLACE_REGEX = new RegExp(
  `^(${PROXY_SCHEMES_PATTERN})(?:%3a\\/\\/|%3a%2f%2f)`,
  "i"
);
function splitConcatenatedLinks(text) {
  if (!text || typeof text !== "string") return [];
  const lines = text.split(/[\r\n]+/);
  const rawLinks = [];
  for (const line of lines) {
    const trimmed = line.trim();
    if (!trimmed || trimmed.startsWith("#")) continue;
    if (/^(?:https?:\/\/t\.me\/(?:socks|proxy)\?|tg:\/\/(?:socks|proxy)\?)/i.test(trimmed)) {
      rawLinks.push(trimmed);
      continue;
    }
    const allMatches = Array.from(trimmed.matchAll(URI_BOUNDARY_REGEX));
    const matches = allMatches.filter((m) => {
      if (m.index === 0) return true;
      const matchedText = m[0].toLowerCase();
      if (matchedText.startsWith("http://") || matchedText.startsWith("https://")) {
        const prevChar = trimmed[m.index - 1];
        if (prevChar === "@" || prevChar === "=" || prevChar === "&" || prevChar === ":" || prevChar === "%" || prevChar === "?") {
          return false;
        }
      }
      return true;
    });
    if (matches.length === 0) {
      continue;
    }
    if (matches.length === 1 && matches[0].index === 0) {
      let clean = trimmed.replace(/[.,;()\[\]"'<>` \t\r]+$/g, "").trim();
      clean = clean.replace(SCHEMES_REPLACE_REGEX, (m, p) => `${p}://`);
      if (clean) rawLinks.push(clean);
      continue;
    }
    for (let i2 = 0; i2 < matches.length; i2++) {
      const start = matches[i2].index;
      const end = i2 + 1 < matches.length ? matches[i2 + 1].index : trimmed.length;
      let chunk = trimmed.slice(start, end).trim();
      chunk = chunk.replace(/[.,;()\[\]"'<>` \t\r]+$/g, "").trim();
      chunk = chunk.replace(SCHEMES_REPLACE_REGEX, (m, p) => `${p}://`);
      if (chunk) rawLinks.push(chunk);
    }
  }
  return rawLinks;
}
function normalizeUriForUrlParsing(uri) {
  return uri.replace(/^([a-z0-9_-]+:\/\/[^@]+@)([0-9a-fA-F:]+):(\d+)(.*)$/, (m, prefix, host, port, rest) => {
    if (host.includes(":") && !host.startsWith("[")) {
      return `${prefix}[${host}]:${port}${rest}`;
    }
    return m;
  });
}
function parseUriConfig(uri) {
  uri = removeControlChars(String(uri || "")).trim();
  if (!uri) return null;
  uri = normalizeUriForUrlParsing(uri);
  try {
    const low = uri.toLowerCase();
    if (low.startsWith("https://t.me/socks") || low.startsWith("https://t.me/proxy") || low.startsWith("tg://socks") || low.startsWith("tg://proxy")) {
      const parsedUrl = new URL(uri.replace(/^tg:\/\//i, "https://t.me/"));
      const server = parsedUrl.searchParams.get("server");
      const port = parseInt(parsedUrl.searchParams.get("port"), 10);
      const user = parsedUrl.searchParams.get("user") || "";
      const pass = parsedUrl.searchParams.get("pass") || "";
      if (!server || isNaN(port)) return null;
      return {
        name: `TG-Proxy-${server}:${port}`,
        protocol: "socks5",
        server,
        serverPort: port,
        username: user,
        password: pass
      };
    }
    if (low.startsWith("vless://") || low.startsWith("trojan://")) {
      const isVless = low.startsWith("vless://");
      const proto = isVless ? "vless" : "trojan";
      const parsedUrl = new URL(uri);
      const rawUserPart = decodeURIComponent(parsedUrl.username || "");
      const rawPassPart = decodeURIComponent(parsedUrl.password || "");
      const uuidOrPass = (isVless && /^[0-9a-fA-F]{4}$/.test(rawPassPart))
        ? `${rawUserPart}:${rawPassPart}`
        : rawUserPart;
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || 443;
      const q = parsedUrl.searchParams;
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")) : "";
      const name = cleanProxyName(rawHash, proto);
      let security = q.get("security") || "none";
      const flowVal = q.get("flow") || "";
      if (flowVal && security === "none") security = "tls";
      const netVal = q.get("type") || "tcp";
      const isXhttpNet = netVal === "xhttp" || netVal === "splithttp";
      let extraObj = null;
      const rawExtraStr = q.get("extra") || "";
      if (rawExtraStr) {
        try { extraObj = JSON.parse(rawExtraStr); } catch {}
      }
      const resolvedHost = q.has("host")
        ? (q.get("host") || "")
        : (isXhttpNet ? "" : (q.get("sni") || ""));
      const resolvedMode = q.get("mode") || extraObj?.mode || "";
      const resolvedXPad = q.get("x_padding_bytes") || q.get("xPaddingBytes") || extraObj?.xPaddingBytes || extraObj?.x_padding_bytes || "";
      const mlkemRaw = q.get("support-x25519mlkem768") ?? q.get("support_x25519mlkem768") ?? "";
      const supportMlkem = mlkemRaw === "true" || mlkemRaw === "1";
      const parsedAlpn = q.get("alpn") ? q.get("alpn").split(",").map((s) => s.trim()).filter(Boolean) : void 0;
      const isInsecure = q.get("allowInsecure") === "1" || q.get("allowInsecure") === "true" || q.get("insecure") === "1" || q.get("insecure") === "true";
      return {
        name,
        protocol: proto,
        server,
        serverPort: port,
        uuid: uuidOrPass,
        password: uuidOrPass,
        flow: flowVal,
        encryption: q.get("encryption") || "none",
        network: netVal,
        path: q.get("path") || "",
        host: resolvedHost,
        serviceName: q.get("serviceName") || q.get("service") || "",
        authority: q.get("authority") || "",
        mode: resolvedMode || void 0,
        xPaddingBytes: resolvedXPad || void 0,
        extra: extraObj || void 0,
        supportX25519mlkem768: supportMlkem || void 0,
        insecure: isInsecure || void 0,
        security,
        tls: security === "tls" || security === "reality",
        reality: security === "reality",
        sni: q.get("sni") || q.get("peer") || server,
        fingerprint: q.get("fp") || "chrome",
        publicKey: q.get("pbk") || "",
        shortId: q.get("sid") || "",
        spiderX: q.get("spx") || "",
        alpn: parsedAlpn && parsedAlpn.length ? parsedAlpn : void 0
      };
    }
    if (low.startsWith("vmess://")) {
      const b64 = uri.slice(8).trim();
      const jsonStr = base64DecodeSafe(b64).toString("utf8");
      const v = JSON.parse(jsonStr);
      const name = cleanProxyName(v.ps, "vmess");
      let vExtra = null;
      if (v.extra) {
        if (typeof v.extra === "object") vExtra = v.extra;
        else { try { vExtra = JSON.parse(String(v.extra)); } catch {} }
      }
      const vAlpn = Array.isArray(v.alpn)
        ? v.alpn.map((s) => String(s).trim()).filter(Boolean)
        : (v.alpn ? String(v.alpn).split(",").map((s) => s.trim()).filter(Boolean) : void 0);
      const vMode = v.mode || vExtra?.mode || "";
      const vXPad = v.x_padding_bytes || v.xPaddingBytes || vExtra?.xPaddingBytes || vExtra?.x_padding_bytes || "";
      const vInsecure = v.allowInsecure === true || v.allowInsecure === "1" || v.allowInsecure === "true" || v.insecure === true || v.insecure === "1";
      return {
        name,
        protocol: "vmess",
        server: v.add,
        serverPort: parseInt(v.port, 10) || 443,
        uuid: v.id,
        password: v.id,
        alterId: parseInt(v.aid, 10) || 0,
        security: v.scy || "auto",
        network: v.net || "tcp",
        path: v.path || "",
        host: v.host !== void 0 ? String(v.host) : "",
        tls: v.tls === "tls" || v.tls === true,
        sni: v.sni || v.host || v.add,
        fingerprint: v.fp || "chrome",
        alpn: vAlpn && vAlpn.length ? vAlpn : void 0,
        mode: vMode || void 0,
        xPaddingBytes: vXPad || void 0,
        extra: vExtra || void 0,
        insecure: vInsecure || void 0,
        serviceName: v.path || ""
      };
    }
    if (low.startsWith("hysteria2://") || low.startsWith("hy2://")) {
      const cleanUri = uri.replace(/^(?:hysteria2|hy2):\/\//i, "http://");
      const parsedUrl = new URL(cleanUri);
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || 443;
      const password = decodeURIComponent(parsedUrl.username || parsedUrl.password || "");
      const q = parsedUrl.searchParams;
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")) : "";
      const name = cleanProxyName(rawHash, "hy2");
      return {
        name,
        protocol: "hysteria2",
        server,
        serverPort: port,
        password,
        sni: q.get("sni") || server,
        insecure: q.get("insecure") === "1" || q.get("insecure") === "true",
        obfs: q.get("obfs") || "",
        obfsPassword: q.get("obfs-password") || "",
        alpn: q.get("alpn") ? q.get("alpn").split(",") : ["h3"]
      };
    }
    if (low.startsWith("hysteria://")) {
      const cleanUri = uri.replace(/^hysteria:\/\//i, "http://");
      const parsedUrl = new URL(cleanUri);
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || 443;
      const q = parsedUrl.searchParams;
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")) : "";
      const name = cleanProxyName(rawHash, "hysteria");
      return {
        name,
        protocol: "hysteria",
        server,
        serverPort: port,
        auth_str: q.get("auth") || q.get("obfsParam") || decodeURIComponent(parsedUrl.username || ""),
        protocolParam: q.get("protocol") || "udp",
        up: q.get("upmbps") || "50 Mbps",
        down: q.get("downmbps") || "100 Mbps",
        sni: q.get("peer") || q.get("sni") || server,
        insecure: q.get("insecure") === "1",
        alpn: q.get("alpn") ? q.get("alpn").split(",") : ["h3"]
      };
    }
    if (low.startsWith("tuic://")) {
      const cleanUri = uri.replace(/^tuic:\/\//i, "http://");
      const parsedUrl = new URL(cleanUri);
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || 443;
      const uuid = decodeURIComponent(parsedUrl.username || "");
      const password = decodeURIComponent(parsedUrl.password || "");
      const q = parsedUrl.searchParams;
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")) : "";
      const name = cleanProxyName(rawHash, "tuic");
      return {
        name,
        protocol: "tuic",
        server,
        serverPort: port,
        uuid,
        password,
        congestion_control: q.get("congestion_control") || "bbr",
        udp_relay_mode: q.get("udp_relay_mode") || "native",
        sni: q.get("sni") || server,
        alpn: q.get("alpn") ? q.get("alpn").split(",") : ["h3"]
      };
    }
    if (low.startsWith("wireguard://") || low.startsWith("wg://")) {
      const cleanUri = uri.replace(/^(?:wireguard|wg):\/\//i, "http://");
      const parsedUrl = new URL(cleanUri);
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || 51820;
      const privKey = decodeURIComponent(parsedUrl.username || "");
      const q = parsedUrl.searchParams;
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")).replace(/\+/g, " ") : "";
      const name = cleanProxyName(rawHash, "wireguard");
      let reserved;
      const rawReserved = q.get("reserved");
      if (rawReserved) {
        const cleanRes = rawReserved.trim().replace(/^\[|\]$/g, "");
        if (cleanRes.includes(",")) {
          reserved = cleanRes.split(",").map((x2) => parseInt(x2.trim(), 10)).filter((n) => !isNaN(n));
        } else if (!isNaN(parseInt(cleanRes, 10))) {
          reserved = [parseInt(cleanRes, 10)];
        }
      }
      const rawKa = q.get("keepalive") || q.get("persistent-keepalive") || q.get("persistent_keepalive");
      const keepalive = rawKa && !isNaN(parseInt(rawKa, 10)) ? parseInt(rawKa, 10) : void 0;
      const awg = {};
      const wnoisecount = q.get("wnoisecount") || q.get("jc");
      if (wnoisecount && !isNaN(parseInt(wnoisecount, 10))) awg.jc = parseInt(wnoisecount, 10);
      const wpayloadsize = q.get("wpayloadsize") || q.get("payloadsize");
      if (wpayloadsize) {
        if (wpayloadsize.includes("-")) {
          const [p1, p22] = wpayloadsize.split("-");
          if (!isNaN(parseInt(p1, 10)) && !isNaN(parseInt(p22, 10))) {
            awg.jmin = parseInt(p1, 10);
            awg.jmax = parseInt(p22, 10);
          }
        } else if (!isNaN(parseInt(wpayloadsize, 10))) {
          awg.jmin = parseInt(wpayloadsize, 10);
          awg.jmax = parseInt(wpayloadsize, 10);
        }
      }
      for (const k of ["jmin", "jmax", "s1", "s2", "s3", "s4"]) {
        const v = q.get(k);
        if (v && !isNaN(parseInt(v, 10))) awg[k] = parseInt(v, 10);
      }
      for (const k of ["h1", "h2", "h3", "h4", "wnoise", "wnoisedelay"]) {
        const v = q.get(k);
        if (v) awg[k] = v;
      }
      const rawPsk = q.get("presharedkey") || q.get("presharedKey") || q.get("preshared-key") || q.get("psk") || "";
      const presharedKey = rawPsk && rawPsk.trim() ? rawPsk.trim() : void 0;
      const publicKey = q.get("publickey") || q.get("publicKey") || q.get("public-key") || q.get("pubkey") || "";
      return {
        name,
        protocol: "wireguard",
        server,
        serverPort: port,
        privateKey: privKey || q.get("privateKey") || q.get("private-key") || "",
        publicKey,
        presharedKey,
        localAddress: q.get("address") || q.get("ip") || "172.16.0.2/32",
        reserved: reserved && reserved.length > 0 ? reserved : void 0,
        keepalive,
        wnoise: q.get("wnoise") || void 0,
        wnoisecount: awg.jc,
        wnoisedelay: q.get("wnoisedelay") || void 0,
        wpayloadsize: q.get("wpayloadsize") || q.get("payloadsize") || void 0,
        amneziaOptions: Object.keys(awg).length > 0 ? awg : void 0,
        mtu: parseInt(q.get("mtu") || 1420, 10),
        rawUri: uri
      };
    }
    if (low.startsWith("masque://")) {
      const cleanUri = uri.replace(/^masque:\/\//i, "http://");
      const parsedUrl = new URL(cleanUri);
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || 443;
      const privKey = decodeURIComponent(parsedUrl.username || "");
      const q = parsedUrl.searchParams;
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")).replace(/\+/g, " ") : "";
      const name = cleanProxyName(rawHash, "masque");
      const rawKa = q.get("keepalive") || q.get("persistent-keepalive") || q.get("persistent_keepalive");
      const keepalive = rawKa && !isNaN(parseInt(rawKa, 10)) ? parseInt(rawKa, 10) : void 0;
      const mtu = parseInt(q.get("mtu") || 1280, 10);
      const sni = q.get("sni") || server;
      const insecure = q.get("insecure") === "1" || q.get("allowInsecure") === "1" || q.get("skipCertVerify") === "true";
      const transport = q.get("transport") || q.get("network") || "h2";
      const address = q.get("address") || q.get("ip") || "172.16.0.2/32";
      const remoteDNS = q.get("remoteDNS") || q.get("dns") || "1.1.1.1";
      const awg = {};
      const wnoise = q.get("wnoise");
      if (wnoise) awg.wnoise = wnoise;
      const wnoisecount = q.get("wnoisecount") || q.get("jc");
      if (wnoisecount && !isNaN(parseInt(wnoisecount, 10))) awg.jc = parseInt(wnoisecount, 10);
      const wpayloadsize = q.get("wpayloadsize") || q.get("payloadsize");
      if (wpayloadsize) {
        if (wpayloadsize.includes("-")) {
          const [p1, p22] = wpayloadsize.split("-");
          if (!isNaN(parseInt(p1, 10)) && !isNaN(parseInt(p22, 10))) {
            awg.jmin = parseInt(p1, 10);
            awg.jmax = parseInt(p22, 10);
          }
        }
      }
      const wnoisedelay = q.get("wnoisedelay");
      if (wnoisedelay) awg.wnoisedelay = wnoisedelay;
      return {
        name,
        protocol: "masque",
        server,
        serverPort: port,
        privateKey: privKey || q.get("privateKey") || q.get("private-key") || "",
        publicKey: q.get("publicKey") || q.get("public-key") || q.get("publickey") || "",
        localAddress: address,
        address,
        mtu,
        remoteDNS,
        dns: [remoteDNS],
        sni,
        network: transport,
        transport,
        insecure,
        skipCertVerify: insecure,
        keepalive,
        wnoise,
        wnoisecount: awg.jc,
        wnoisedelay,
        wpayloadsize,
        amneziaOptions: Object.keys(awg).length > 0 ? awg : void 0,
        rawUri: uri
      };
    }
    for (const dp of DNS_PROTOCOLS) {
      if (low.startsWith(`${dp}://`)) {
        const hashIdx = uri.indexOf("#");
        const rawHash = hashIdx !== -1 ? decodeURIComponent(uri.slice(hashIdx + 1)).replace(/\+/g, " ") : "";
        const name = cleanProxyName(rawHash, dp);
        return {
          name,
          protocol: dp,
          isDnsTunnel: true,
          rawUri: uri,
          server: "dns-tunnel",
          serverPort: 53
        };
      }
    }
    if (low.startsWith("ss://")) {
      let rest = uri.slice(5).trim();
      const hashIdx = rest.indexOf("#");
      let rawName = "";
      if (hashIdx !== -1) {
        rawName = decodeURIComponent(rest.slice(hashIdx + 1));
        rest = rest.slice(0, hashIdx);
      }
      const name = cleanProxyName(rawName, "ss");
      let queryStr = "";
      const qIdx = rest.indexOf("?");
      if (qIdx !== -1) {
        queryStr = rest.slice(qIdx + 1);
        rest = rest.slice(0, qIdx);
      }
      let auth = "";
      let server = "";
      let port = 8388;
      if (rest.includes("@")) {
        const atIdx = rest.lastIndexOf("@");
        auth = rest.slice(0, atIdx);
        const hostPort = rest.slice(atIdx + 1);
        const col = hostPort.lastIndexOf(":");
        server = hostPort.slice(0, col).replace(/^\[/, "").replace(/\]$/, "");
        port = parseInt(hostPort.slice(col + 1), 10) || 8388;
      } else {
        const decoded = base64DecodeSafe(rest).toString("utf8");
        const atIdx = decoded.lastIndexOf("@");
        auth = decoded.slice(0, atIdx);
        const hostPort = decoded.slice(atIdx + 1);
        const col = hostPort.lastIndexOf(":");
        server = hostPort.slice(0, col).replace(/^\[/, "").replace(/\]$/, "");
        port = parseInt(hostPort.slice(col + 1), 10) || 8388;
      }
      let method = "aes-128-gcm";
      let password = "";
      try {
        let userPass = auth;
        if (!auth.includes(":")) {
          userPass = base64DecodeSafe(auth).toString("utf8");
        }
        const sep = userPass.indexOf(":");
        if (sep !== -1) {
          method = userPass.slice(0, sep);
          password = userPass.slice(sep + 1);
          try {
            const decMethod = base64DecodeSafe(method).toString("utf8");
            if (decMethod && /^[a-zA-Z0-9_-]+$/.test(decMethod) && (decMethod.includes("2022-") || decMethod.includes("aes-") || decMethod.includes("chacha20") || decMethod.includes("rc4"))) {
              method = decMethod;
            }
          } catch {
          }
          try {
            const curBuf = Buffer.from(password, "base64");
            const decPass = base64DecodeSafe(password).toString("utf8");
            if (decPass) {
              const testBuf = Buffer.from(decPass, "base64");
              if (testBuf.length === 16 || testBuf.length === 32) {
                if (curBuf.length !== 16 && curBuf.length !== 32) {
                  password = decPass;
                } else if (method.includes("2022-") && curBuf.length > 32) {
                  password = decPass;
                }
              } else if (auth.includes(":") && !method.includes("2022-") && /^[ -~]+$/.test(decPass) && decPass.length > 0) {
                password = decPass;
              }
            }
          } catch {
          }
        } else {
          password = userPass;
        }
      } catch {
        password = auth;
      }
      return {
        name,
        protocol: "shadowsocks",
        server,
        serverPort: port,
        method,
        password
      };
    }
    if (low.startsWith("ssr://")) {
      let raw = uri.slice(6).trim();
      if (!raw.includes(":") || !raw.includes("/")) {
        const decoded = base64DecodeSafe(raw).toString("utf8");
        if (decoded) raw = decoded;
      }
      const [mainPart, queryPart] = raw.split("/?", 2);
      const parts = mainPart.split(":");
      if (parts.length >= 6) {
        const server = parts[0];
        const port = parseInt(parts[1], 10);
        const ssrProto = parts[2];
        const method = parts[3];
        const obfs = parts[4];
        let password = parts[5];
        try {
          const decPass = base64DecodeSafe(password).toString("utf8");
          if (decPass) password = decPass;
        } catch {
        }
        let name = `SSR-${server}:${port}`;
        if (queryPart) {
          const sp = new URLSearchParams(queryPart);
          const remarks = sp.get("remarks");
          if (remarks) {
            try {
              name = cleanProxyName(base64DecodeSafe(remarks).toString("utf8"), "ssr");
            } catch {
              name = cleanProxyName(remarks, "ssr");
            }
          }
        }
        return {
          name,
          protocol: "shadowsocksr",
          server,
          serverPort: port,
          method,
          password,
          ssrProtocol: ssrProto,
          obfs
        };
      }
    }
    if (low.startsWith("socks5://") || low.startsWith("socks://")) {
      const cleanUri = uri.replace(/^socks5?:\/\//i, "http://");
      const parsedUrl = new URL(cleanUri);
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || 1080;
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")) : "";
      const name = cleanProxyName(rawHash, "socks5");
      return {
        name,
        protocol: "socks5",
        server,
        serverPort: port,
        username: decodeURIComponent(parsedUrl.username || ""),
        password: decodeURIComponent(parsedUrl.password || "")
      };
    }
    if (low.startsWith("http://") || low.startsWith("https://")) {
      const parsedUrl = new URL(uri);
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || (low.startsWith("https://") ? 443 : 80);
      const rawUser = decodeURIComponent(parsedUrl.username || "");
      const rawPass = decodeURIComponent(parsedUrl.password || "");
      const hasAuth = Boolean(rawUser || rawPass);
      const isIp = /^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(server) || server.includes(":");
      const isStandardWebPort = port === 80 && !low.startsWith("https://") || port === 443 && low.startsWith("https://");
      const NON_PROXY_DOMAINS = /^(?:.*\.)?(?:google\.[a-z.]+|googleusercontent\.com|googleapis\.com|gstatic\.com|apple\.com|icloud\.com|t\.me|telegram\.[a-z.]+|github\.com|githubusercontent\.com|gitlab\.com|workers\.dev|pages\.dev|cloudflare\.com|youtube\.com|youtu\.be|twitter\.com|x\.com|instagram\.com|facebook\.com|wikipedia\.org|play\.google\.com|apps\.apple\.com|drive\.google\.com|bit\.ly|tinyurl\.com|cutt\.ly)$/i;
      if (NON_PROXY_DOMAINS.test(server)) {
        return null;
      }
      if (!hasAuth && isStandardWebPort && !isIp) {
        return null;
      }
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")) : "";
      const name = cleanProxyName(rawHash, "http");
      return {
        name,
        protocol: "http",
        server,
        serverPort: port,
        tls: low.startsWith("https://"),
        username: rawUser,
        password: rawPass
      };
    }
    if (low.startsWith("anytls://") || low.startsWith("snell://") || low.startsWith("ssh://")) {
      const prefix = low.split("://")[0];
      const cleanUri = uri.replace(/^[a-z0-9]+:\/\//i, "http://");
      const parsedUrl = new URL(cleanUri);
      const server = parsedUrl.hostname;
      const port = parseInt(parsedUrl.port, 10) || 443;
      const rawHash = parsedUrl.hash ? decodeURIComponent(parsedUrl.hash.replace(/^#/, "")) : "";
      const name = cleanProxyName(rawHash, prefix);
      const q = parsedUrl.searchParams;
      const res = {
        name,
        protocol: prefix,
        server,
        serverPort: port,
        password: decodeURIComponent(parsedUrl.username || parsedUrl.password || ""),
        psk: decodeURIComponent(parsedUrl.username || parsedUrl.password || ""),
        username: decodeURIComponent(parsedUrl.username || "")
      };
      if (prefix === "snell") {
        if (q.get("version")) res.version = parseInt(q.get("version"), 10);
        if (q.get("mode")) res.mode = q.get("mode");
        if (q.get("userkey")) res.userkey = q.get("userkey");
        if (q.get("psk")) res.psk = q.get("psk");
        if (res.version === 6) {
          delete res.obfs;
        } else {
          if (q.get("obfs")) res.obfs = q.get("obfs");
          if (q.get("host")) res.host = q.get("host");
        }
      }
      return res;
    }
  } catch {
    return null;
  }
  return null;
}
async function parseSubscription(input, options = {}) {
  let content = String(input || "").trim();
  const isAlreadyStructured = /^(proxies|proxy-providers)\s*:/m.test(content) || content.includes("proxy-providers:") && (content.includes("interval:") || content.includes("http") || content.includes("type:")) || content.includes("proxies:") && (content.includes("proxy-groups:") || content.includes("rules:") || content.includes("port:")) || content.startsWith("{") && content.includes('"outbounds"');
  const urlMatches = !isAlreadyStructured ? content.match(/https?:\/\/[^\s\r\n\t<>"']+/gi) : null;
  if (urlMatches && urlMatches.length > 0) {
    let candidateUrl = urlMatches.find((u) => {
      const low = u.toLowerCase();
      if (low.includes("t.me/") && !low.includes("/socks?") && !low.includes("/proxy?")) return false;
      if (low.includes("play.google.com") || low.includes("apps.apple.com")) return false;
      return true;
    });
    if (candidateUrl) {
      candidateUrl = normalizeSubscriptionUrl(candidateUrl);
    }
    const hasExplicitRawConfigs = /^(?:vless|vmess|trojan|ss|ssr|hysteria2|hy2|wireguard|tuic):\/\//m.test(content);
    if (candidateUrl && (!hasExplicitRawConfigs || candidateUrl.includes("drive.google.com") || candidateUrl.includes("raw.githubusercontent") || candidateUrl.includes("/sub") || candidateUrl.includes("#sub") || candidateUrl.includes("token="))) {
      try {
        const res = await fetch(candidateUrl, {
          signal: AbortSignal.timeout(3e3),
          headers: {
            "User-Agent": "ClashMeta/v1.19.0 Mihomo/1.19.0 sing-box/1.14.0 v2rayNG/1.8.5"
          }
        });
        if (res.ok) {
          const fetchedText = (await res.text()).trim();
          if (fetchedText.length > 20 && !fetchedText.includes("<!DOCTYPE html>") && !fetchedText.includes("<html")) {
            content = fetchedText;
          } else if (fetchedText.includes("drive.google.com") && fetchedText.includes("confirm=")) {
            const confirmMatch = fetchedText.match(/confirm=([0-9A-Za-z_]+)/);
            if (confirmMatch) {
              const confirmUrl = candidateUrl + "&confirm=" + confirmMatch[1];
              const cRes = await fetch(confirmUrl, { signal: AbortSignal.timeout(3e3) });
              if (cRes.ok) content = (await cRes.text()).trim();
            }
          } else if (urlMatches.length === 1 && !hasExplicitRawConfigs) {
            content = fetchedText;
          }
        }
      } catch (err2) {
        if (urlMatches.length === 1 && !hasExplicitRawConfigs) {
          throw new Error(`\u062E\u0637\u0627 \u062F\u0631 \u062F\u0627\u0646\u0644\u0648\u062F \u0644\u06CC\u0646\u06A9 \u0627\u0634\u062A\u0631\u0627\u06A9: ${err2.message}`);
        }
      }
    }
  }
  if (content.startsWith("{") && (content.includes('"private_key"') || content.includes('"endpoint_h2_v4"') || content.includes('"endpoint_pub_key"'))) {
    try {
      const uJson = JSON.parse(content);
      if (uJson.private_key && (uJson.endpoint_h2_v4 || uJson.endpoint_v4 || uJson.endpoint_pub_key)) {
        let rawPub = uJson.endpoint_pub_key || "";
        rawPub = rawPub.replace(/-----BEGIN [A-Z ]+-----/g, "").replace(/-----END [A-Z ]+-----/g, "").replace(/[\r\n\s]/g, "");
        const srv = uJson.endpoint_h2_v4 || uJson.endpoint_v4 || "162.159.199.71";
        const masqueProfile = {
          name: options.fileName ? options.fileName.replace(/\.(json|conf|txt|text|yam|yaml|yml)$/i, "") : "MASQUE H2 WARP",
          type: "masque",
          protocol: "masque",
          server: srv,
          serverPort: 4443,
          network: uJson.endpoint_h2_v4 ? "h2" : "h3",
          sni: "consumer-masque.cloudflareclient.com",
          privateKey: uJson.private_key,
          publicKey: rawPub,
          ip: uJson.ipv4 || "172.16.0.2",
          localAddress: uJson.ipv4 || "172.16.0.2",
          ipv6: uJson.ipv6 || "",
          udp: true,
          remoteDnsResolve: true,
          dns: ["1.1.1.1", "1.0.0.1"]
        };
        return {
          type: "usque",
          name: options.fileName || "Usque-MASQUE",
          profiles: [masqueProfile]
        };
      }
    } catch {
    }
  }
  if (content.startsWith("{") && (content.includes('"proxies"') || content.includes('"proxy-providers"'))) {
    try {
      const jsonObj = JSON.parse(content);
      if (Array.isArray(jsonObj.proxies) && jsonObj.proxies.length > 0) {
        const proxies = jsonObj.proxies.map((p) => ({
          name: p.name || `${(p.type || "proxy").toUpperCase()}-${p.server}`,
          protocol: String(p.type || "vless").toLowerCase(),
          server: p.server,
          serverPort: p.port,
          uuid: p.uuid || p.password,
          password: p.password || p.uuid,
          cipher: p.cipher,
          flow: p.flow,
          network: p.network || "tcp",
          tls: Boolean(p.tls),
          reality: Boolean(p["reality-opts"]),
          publicKey: p["reality-opts"]?.["public-key"] || "",
          shortId: p["reality-opts"]?.["short-id"] || "",
          sni: p.servername || p.sni || "",
          fingerprint: p["client-fingerprint"] || "chrome",
          path: p["ws-opts"]?.path || p["grpc-opts"]?.["grpc-service-name"] || "",
          host: p["ws-opts"]?.headers?.Host || "",
          raw: p
        }));
        return {
          type: "mihomo_json",
          name: options.fileName || "Clash-JSON",
          profiles: proxies
        };
      }
    } catch {
    }
  }
  if (/^(proxies|proxy-providers)\s*:/m.test(content) || content.includes("proxy-providers:") && (content.includes("interval:") || content.includes("http") || content.includes("type:")) || content.includes("port:") && content.includes("rules:") || /^\s*-\s*(name|server|type)\s*:/m.test(content)) {
    return await parseMihomoYamlAsync(content, options.fileName || "Subscription-Clash");
  }
  if (content.startsWith("{") && content.includes('"outbounds"')) {
    try {
      const jsonObj = JSON.parse(content);
      const hasSingboxType = jsonObj.outbounds?.some((o) => o.type && !o.protocol);
      if (hasSingboxType) {
        return parseSingboxJson(content, options.fileName || "Subscription-Singbox");
      } else {
        const xrayProfiles = [];
        for (let i2 = 0; i2 < (jsonObj.outbounds || []).length; i2++) {
          const o = jsonObj.outbounds[i2];
          const proto = String(o.protocol || "").toLowerCase();
          if (!proto || proto === "freedom" || proto === "blackhole" || proto === "dns") continue;
          const s = o.settings?.vnext?.[0] || o.settings?.servers?.[0] || {};
          const user = s.users?.[0] || {};
          const stream = o.streamSettings || {};
          const ws = stream.wsSettings || {};
          const grpc = stream.grpcSettings || {};
          const tls = stream.security === "tls" || stream.security === "reality";
          const reality = stream.realitySettings || {};
          xrayProfiles.push({
            name: o.tag || `${proto.toUpperCase()}-${s.address || "Server"}-${i2 + 1}`,
            protocol: proto,
            server: s.address || "",
            serverPort: s.port || 443,
            uuid: user.id || "",
            password: user.password || s.password || user.id || "",
            flow: user.flow || "",
            alterId: user.alterId ?? 0,
            network: stream.network || "tcp",
            security: stream.security || (tls ? "tls" : "none"),
            tls,
            reality: stream.security === "reality",
            sni: reality.serverName || stream.tlsSettings?.serverName || ws.headers?.Host || "",
            fingerprint: reality.fingerprint || stream.tlsSettings?.fingerprint || "chrome",
            publicKey: reality.publicKey || "",
            shortId: reality.shortId || "",
            path: ws.path || "",
            host: ws.headers?.Host || "",
            serviceName: grpc.serviceName || ""
          });
        }
        if (xrayProfiles.length > 0) {
          return {
            type: "xray_json",
            name: options.fileName || "Xray-JSON",
            profiles: xrayProfiles,
            parsed: jsonObj
          };
        }
      }
    } catch {
      return parseSingboxJson(content, options.fileName || "Subscription-Singbox");
    }
  }
  let text = content;
  if (!content.includes("://") && /^[A-Za-z0-9+/=\s_-]+$/.test(content)) {
    try {
      const decoded = base64DecodeSafe(content).toString("utf8");
      if (decoded.includes("://")) {
        text = decoded;
      }
    } catch {
    }
  }
  const rawLinks = splitConcatenatedLinks(text);
  const parsedProfiles = [];
  for (const link of rawLinks) {
    const p = parseUriConfig(link);
    if (p) parsedProfiles.push(p);
  }
  const shouldFilter = options.filter === true || options.autoFilter === true || options.skipFilter === false && (options.filterDuplicates !== false || options.filterBroken !== false);
  const profiles = shouldFilter ? filterAndDeduplicateProxies(parsedProfiles, options) : parsedProfiles;
  if (profiles.length === 0 && parsedProfiles.length === 0) {
    throw new Error("\u0647\u06CC\u0686 \u06A9\u0627\u0646\u0641\u06CC\u06AF\u06CC \u062F\u0631 \u0644\u06CC\u0646\u06A9 \u0627\u0634\u062A\u0631\u0627\u06A9 \u06CC\u0627 \u0645\u062A\u0646 \u0627\u0631\u0633\u0627\u0644\u06CC \u06CC\u0627\u0641\u062A \u0646\u0634\u062F.");
  }
  return {
    type: "subscription",
    name: options.fileName || `Subscription (${profiles.length} \u06A9\u0627\u0646\u0641\u06CC\u06AF)`,
    profiles
  };
}

// src/parsers/singbox_builder.js
function buildSingboxOutbound(p, index) {
  if (!p || !p.server) return null;
  let proto = String(p.protocol || p.type || "vless").toLowerCase();
  if (proto === "v2ray") {
    const ct = Number(p.configType || p.v2rayProfile?.configType);
    if (ct === 5) proto = "vless";
    else if (ct === 2) proto = "vmess";
    else if (ct === 4) proto = "trojan";
    else if (ct === 3) proto = "shadowsocks";
    else if (p.reality || p.publicKey) proto = "vless";
    else if (p.alterId !== void 0) proto = "vmess";
    else if (p.password && !p.uuid) proto = "trojan";
    else proto = "vless";
  }
  const tag = removeControlChars(p.name || `Proxy-${index + 1}`);
  const server = String(p.server || "").trim().replace(/^\[|\]$/g, "");
  const port = parseInt(p.serverPort || p.port || 443, 10);
  const net = String(p.network || p.net || "tcp").toLowerCase();
  const tls = p.tls || p.security === "tls" || p.reality || p.security === "reality";
  let rawSni = p.sni || p.host || p.servername || "";
  let cleanSni = String(rawSni || "").trim().replace(/^\[|\]$/g, "");
  if (/^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(cleanSni) || cleanSni.includes(":")) {
    cleanSni = "";
  }
  if (!cleanSni && server && !/^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(server) && !server.includes(":")) {
    cleanSni = server;
  }
  const sni = cleanSni;
  const outbound = {
    type: proto === "shadowsocks" ? "shadowsocks" : proto === "wireguard" ? "wireguard" : proto === "socks5" ? "socks" : proto,
    tag,
    server,
    server_port: port
  };
  if (proto === "vless") {
    outbound.uuid = p.uuid || p.password || "";
    if (!outbound.uuid) return null;
    if (net === "tcp" && p.flow && String(p.flow).toLowerCase().includes("vision")) {
      outbound.flow = "xtls-rprx-vision";
    }
    outbound.packet_encoding = "xudp";
  } else if (proto === "vmess") {
    outbound.uuid = p.uuid || p.password || "";
    if (!outbound.uuid) return null;
    outbound.alter_id = parseInt(p.alterId ?? 0, 10);
    const validVmessSec = /* @__PURE__ */ new Set(["auto", "aes-128-gcm", "chacha20-poly1305", "none", "zero"]);
    let vmessSec = "auto";
    if (p.cipher && validVmessSec.has(String(p.cipher).toLowerCase())) {
      vmessSec = String(p.cipher).toLowerCase();
    } else if (p.security && validVmessSec.has(String(p.security).toLowerCase())) {
      vmessSec = String(p.security).toLowerCase();
    }
    outbound.security = vmessSec;
    outbound.packet_encoding = "xudp";
  } else if (proto === "trojan") {
    outbound.password = p.password || p.uuid || "";
    if (!outbound.password) return null;
  } else if (proto === "shadowsocks" || proto === "ss") {
    let cipher = p.method || p.cipher || "aes-128-gcm";
    if (cipher === "chacha20") cipher = "chacha20-ietf-poly1305";
    let pass = String(p.password || p.secret || "");
    if (!pass) return null;
    if (cipher.includes("2022-")) {
      const targetLen = cipher.includes("256") || cipher.includes("chacha20") ? 32 : 16;
      let buf;
      try {
        buf = Buffer.from(pass, "base64");
        if (buf.length !== targetLen) {
          buf = Buffer.from(pass);
        }
      } catch {
        buf = Buffer.from(pass);
      }
      if (buf.length !== targetLen) {
        cipher = "aes-128-gcm";
      } else {
        pass = buf.toString("base64");
      }
    }
    outbound.type = "shadowsocks";
    outbound.method = cipher;
    outbound.password = pass;
  } else if (proto === "hysteria2" || proto === "hy2") {
    outbound.type = "hysteria2";
    outbound.password = p.password || "";
    if (!outbound.password) return null;
    const obfsPass = p.obfsPassword || p.obfs_password || p["obfs-password"];
    if (p.obfs && obfsPass && String(obfsPass).trim()) {
      outbound.obfs = {
        type: p.obfs,
        password: String(obfsPass).trim()
      };
    }
  } else if (proto === "hysteria") {
    outbound.type = "hysteria";
    outbound.auth_str = p.auth_str || p.auth || p.password || "";
    if (!outbound.auth_str) return null;
    outbound.up_mbps = parseInt(p.up || "50", 10) || 50;
    outbound.down_mbps = parseInt(p.down || "100", 10) || 100;
  } else if (proto === "tuic") {
    outbound.type = "tuic";
    outbound.uuid = p.uuid || "";
    outbound.password = p.password || "";
    if (!outbound.uuid && !outbound.password) return null;
    outbound.congestion_control = p.congestion_control || "bbr";
    outbound.udp_relay_mode = p.udp_relay_mode || "native";
    outbound.zero_rtt_handshake = true;
  } else if (proto === "wireguard" || proto === "wg") {
    delete outbound.server;
    delete outbound.server_port;
    outbound._isEndpoint = true;
    outbound.type = "wireguard";
    outbound.name = `wg${index}`;
    let rawAddr = p.localAddress || p.address || "172.16.0.2/32";
    if (Array.isArray(rawAddr)) rawAddr = rawAddr[0];
    rawAddr = String(rawAddr).split(",")[0].trim();
    if (!rawAddr.includes("/")) {
      rawAddr = rawAddr.includes(":") ? `${rawAddr}/128` : `${rawAddr}/32`;
    }
    outbound.address = [rawAddr];
    outbound.private_key = p.privateKey || p.secretKey || "";
    if (!outbound.private_key) return null;
    const peer = {
      address: server,
      port,
      public_key: p.publicKey || "bmXOC+F1FxEMF9dyiK2H5/1SUtzH0JuVo51h2wPfgyo=",
      pre_shared_key: p.presharedKey || void 0,
      allowed_ips: ["0.0.0.0/0", "::/0"]
    };
    if (p.reserved) {
      peer.reserved = Array.isArray(p.reserved) ? p.reserved : String(p.reserved).split(",").map((x2) => parseInt(x2.trim(), 10)).filter((n) => !isNaN(n));
    }
    outbound.peers = [peer];
    outbound.mtu = p.mtu || 1420;
  } else if (proto === "socks" || proto === "socks5") {
    outbound.type = "socks";
    outbound.version = "5";
    if (p.username) outbound.username = p.username;
    if (p.password) outbound.password = p.password;
  } else if (proto === "http" || proto === "https") {
    outbound.type = "http";
    if (p.username) outbound.username = p.username;
    if (p.password) outbound.password = p.password;
  } else if (proto === "ssh") {
    outbound.type = "ssh";
    outbound.user = p.user || p.username || "root";
    if (p.password) outbound.password = p.password;
    if (p.privateKey) outbound.private_key = p.privateKey;
    if (p.hostKey) outbound.host_key = [p.hostKey];
  } else if (proto === "anytls") {
    outbound.type = "anytls";
    if (p.password) outbound.password = p.password;
    if (p.idleSessionCheckInterval) outbound.idle_session_check_interval = p.idleSessionCheckInterval;
    if (p.idleSessionTimeout) outbound.idle_session_timeout = p.idleSessionTimeout;
    if (p.minIdleSession) outbound.min_idle_session = p.minIdleSession;
    if (p.clientMetadata) outbound.client_metadata = p.clientMetadata;
  } else if (proto === "naive") {
    outbound.type = "naive";
    outbound.username = p.username || p.user || "";
    outbound.password = p.password || "";
    if (p.insecureConcurrency) outbound.insecure_concurrency = p.insecureConcurrency;
    if (p.streamReceiveWindow) outbound.stream_receive_window = p.streamReceiveWindow;
    if (p.quic) outbound.quic = true;
  } else if (proto === "tailcat" || proto === "tailscale") {
    outbound.type = "tailcat";
    if (p.privateKey) outbound.private_key = p.privateKey;
    if (p.serverPublicKey) outbound.server_public_key = p.serverPublicKey;
    if (p.serverDiscoKey) outbound.server_disco_key = p.serverDiscoKey;
    if (p.preSharedKey || p.psk) outbound.pre_shared_key = p.preSharedKey || p.psk;
    if (p.derpMapUrl) outbound.derp_map_url = p.derpMapUrl;
    if (p.derpRegion) outbound.derp_region = p.derpRegion;
  } else if (proto === "shadowtls") {
    outbound.type = "shadowtls";
    outbound.password = p.password || "";
    outbound.version = parseInt(p.version || 3, 10);
  } else if (proto === "ssr" || proto === "shadowsocksr") {
    const pass = String(p.password || "");
    if (!pass) return null;
    outbound.type = "shadowsocks";
    outbound.method = p.cipher || p.method || "aes-128-cfb";
    outbound.password = pass;
  } else if (proto === "masque") {
    return null;
  }
  const SINGBOX_VALID_TYPES = /* @__PURE__ */ new Set([
    "vless",
    "vmess",
    "trojan",
    "shadowsocks",
    "shadowtls",
    "hysteria",
    "hysteria2",
    "tuic",
    "wireguard",
    "socks",
    "http",
    "ssh",
    "anytls",
    "naive",
    "tailcat",
    "tailscale",
    "tor",
    "direct",
    "block",
    "dns"
  ]);
  if (!SINGBOX_VALID_TYPES.has(outbound.type)) {
    return null;
  }
  if (tls || proto === "trojan" || proto === "hysteria" || proto === "hysteria2" || proto === "tuic" || proto === "anytls" || proto === "naive") {
    const fpRaw = String(p.fingerprint || p.fp || "chrome").toLowerCase().trim();
    const VALID_UTLS = /* @__PURE__ */ new Set(["chrome", "firefox", "safari", "ios", "android", "edge", "360", "qq", "random", "randomized"]);
    const safeFp = VALID_UTLS.has(fpRaw) ? fpRaw : "chrome";
    outbound.tls = {
      enabled: true,
      utls: {
        enabled: true,
        fingerprint: safeFp
      }
    };
    if (sni && String(sni).trim()) {
      outbound.tls.server_name = String(sni).trim();
    }
    if (p.skipCertVerify || p.insecure) {
      outbound.tls.insecure = true;
    }
    if (p.alpn) {
      outbound.tls.alpn = Array.isArray(p.alpn) ? p.alpn : [p.alpn];
    }
    if (p.reality || p.security === "reality") {
      const cleanPk = String(p.publicKey || "").trim().replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
      if (cleanPk) {
        outbound.tls.reality = {
          enabled: true,
          public_key: cleanPk
        };
        if (p.shortId && String(p.shortId).trim()) {
          outbound.tls.reality.short_id = String(p.shortId).trim();
        }
      }
    }
    const certSha = p.certificate_sha256 || p.certSha256 || p.certificateSha256;
    if (certSha) {
      outbound.tls.certificate_sha256 = Array.isArray(certSha) ? certSha : [certSha];
    }
    const certPinning = p.certificate_pinning || p.certificatePinning;
    if (certPinning) {
      outbound.tls.certificate_pinning = certPinning;
    }
  }
  if (p.tcpBrutal || p.tcp_brutal) {
    const tb = p.tcpBrutal || p.tcp_brutal;
    outbound.tcp_brutal = {
      enabled: true,
      up_mbps: tb.up_mbps || tb.up || 50,
      down_mbps: tb.down_mbps || tb.down || 200
    };
  }
  if (net === "ws") {
    let wsPath = p.path || "/";
    wsPath = wsPath.replace(/%(?![\da-fA-F]{2})/g, "%25");
    outbound.transport = {
      type: "ws",
      path: wsPath
    };
    if (p.host && String(p.host).trim()) {
      outbound.transport.headers = { Host: String(p.host).trim() };
    }
  } else if (net === "grpc") {
    outbound.transport = {
      type: "grpc"
    };
    if (p.serviceName && String(p.serviceName).trim()) {
      outbound.transport.service_name = String(p.serviceName).trim();
    }
  } else if (net === "httpupgrade") {
    let huPath = p.path || "/";
    huPath = huPath.replace(/%(?![\da-fA-F]{2})/g, "%25");
    outbound.transport = {
      type: "httpupgrade",
      path: huPath
    };
    if (p.host && String(p.host).trim()) {
      outbound.transport.host = String(p.host).trim();
    }
  } else if (net === "xhttp" || net === "splithttp") {
    let xPath = p.path || "/";
    xPath = xPath.replace(/%(?![\da-fA-F]{2})/g, "%25");
    outbound.transport = {
      type: "http",
      path: xPath
    };
    if (p.host && String(p.host).trim()) {
      outbound.transport.host = [String(p.host).trim()];
    }
  } else if (net === "http" || net === "h2") {
    outbound.transport = {
      type: "http",
      path: p.path || "/"
    };
    if (p.host && String(p.host).trim()) {
      outbound.transport.host = [String(p.host).trim()];
    }
  }
  return outbound;
}
function buildSingboxConfig(rawProfiles, options = {}) {
  const inputList = Array.isArray(rawProfiles) ? rawProfiles : [rawProfiles];
  const profiles = options.skipFilter ? inputList : filterAndDeduplicateProxies(inputList, options);
  const endpoints = [];
  const outbounds = [];
  const proxyTags = [];
  const selectorTag = "\u0627\u0646\u062A\u062E\u0627\u0628 \u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}";
  const autoTag = "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}";
  const usedTags = /* @__PURE__ */ new Set([
    "direct",
    "block",
    selectorTag,
    autoTag,
    "\u062A\u0644\u06AF\u0631\u0627\u0645 \u{1F4AC}",
    "\u06CC\u0648\u062A\u06CC\u0648\u0628 \u25B6\uFE0F",
    "mixed-in",
    "tun-in"
  ]);
  for (let i2 = 0; i2 < profiles.length; i2++) {
    const ob = buildSingboxOutbound(profiles[i2], i2);
    if (ob) {
      let baseTag = removeControlChars(ob.tag || `Proxy-${i2 + 1}`).trim() || `Proxy-${i2 + 1}`;
      let uniqueTag = baseTag;
      let count = 1;
      while (usedTags.has(uniqueTag)) {
        uniqueTag = `${baseTag} #${count++}`;
      }
      usedTags.add(uniqueTag);
      ob.tag = uniqueTag;
      if (ob._isEndpoint) {
        delete ob._isEndpoint;
        endpoints.push(ob);
      } else {
        outbounds.push(ob);
      }
      proxyTags.push(ob.tag);
    }
  }
  if (proxyTags.length === 0) {
    proxyTags.push("direct");
  }
  const config = {
    log: {
      disabled: false,
      level: "warn",
      timestamp: true
    },
    ...endpoints.length > 0 ? { endpoints } : {},
    dns: {
      servers: [
        {
          tag: "dns-remote",
          type: "https",
          server: "1.1.1.1",
          detour: selectorTag
        },
        {
          tag: "dns-direct",
          type: "https",
          server: "178.22.122.100",
          detour: "direct"
        },
        {
          tag: "dns-local",
          type: "local",
          detour: "direct"
        }
      ],
      rules: [
        {
          rule_set: [
            "geosite-category-ads-all",
            "geosite-malware",
            "geosite-phishing",
            "geosite-cryptominers"
          ],
          action: "predefined",
          rcode: "REFUSED"
        },
        {
          domain_suffix: [".ir"],
          rule_set: [
            "geosite-ir",
            "geosite-arvancloud",
            "geosite-derakcloud",
            "geosite-iranserver",
            "geosite-parspack"
          ],
          server: "dns-direct"
        }
      ],
      final: "dns-remote",
      strategy: "prefer_ipv4"
    },
    inbounds: [
      {
        type: "mixed",
        tag: "mixed-in",
        listen: "127.0.0.1",
        listen_port: 2080
      },
      {
        type: "tun",
        tag: "tun-in",
        interface_name: "tun0",
        address: ["172.19.0.1/30"],
        auto_route: true,
        strict_route: true
      }
    ],
    outbounds: [
      {
        type: "selector",
        tag: selectorTag,
        outbounds: [autoTag, ...proxyTags, "direct"]
      },
      {
        type: "urltest",
        tag: autoTag,
        outbounds: proxyTags,
        url: "https://www.gstatic.com/generate_204",
        interval: "3m",
        tolerance: 50
      },
      {
        type: "selector",
        tag: "\u062A\u0644\u06AF\u0631\u0627\u0645 \u{1F4AC}",
        outbounds: [selectorTag, autoTag, ...proxyTags]
      },
      {
        type: "selector",
        tag: "\u06CC\u0648\u062A\u06CC\u0648\u0628 \u25B6\uFE0F",
        outbounds: [selectorTag, autoTag, ...proxyTags]
      },
      {
        type: "selector",
        tag: "\u06AF\u0648\u06AF\u0644 \u{1F30D}",
        outbounds: [selectorTag, autoTag, ...proxyTags]
      },
      {
        type: "selector",
        tag: "\u0647\u0648\u0634 \u0645\u0635\u0646\u0648\u0639\u06CC \u{1F916}",
        outbounds: [selectorTag, autoTag, ...proxyTags]
      },
      ...outbounds,
      {
        type: "direct",
        tag: "direct"
      },
      {
        type: "block",
        tag: "block"
      }
    ],
    route: {
      rule_set: [
        {
          tag: "geosite-ir",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-ir.srs",
          download_detour: "direct"
        },
        {
          tag: "geoip-ir",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geoip-ir.srs",
          download_detour: "direct"
        },
        {
          tag: "geosite-category-ads-all",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-category-ads-all.srs",
          download_detour: "direct"
        },
        {
          tag: "geosite-malware",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-malware.srs",
          download_detour: "direct"
        },
        {
          tag: "geosite-phishing",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-phishing.srs",
          download_detour: "direct"
        },
        {
          tag: "geosite-cryptominers",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-cryptominers.srs",
          download_detour: "direct"
        },
        {
          tag: "geosite-arvancloud",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-arvancloud.srs",
          download_detour: "direct"
        },
        {
          tag: "geosite-derakcloud",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-derakcloud.srs",
          download_detour: "direct"
        },
        {
          tag: "geosite-iranserver",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-iranserver.srs",
          download_detour: "direct"
        },
        {
          tag: "geosite-parspack",
          type: "remote",
          format: "binary",
          url: "https://raw.githubusercontent.com/Chocolate4U/Iran-sing-box-rules/main/rule-set/geosite-parspack.srs",
          download_detour: "direct"
        }
      ],
      rules: [
        {
          action: "sniff"
        },
        {
          protocol: "dns",
          action: "hijack-dns"
        },
        {
          rule_set: [
            "geosite-category-ads-all",
            "geosite-malware",
            "geosite-phishing",
            "geosite-cryptominers"
          ],
          outbound: "block"
        },
        {
          domain_suffix: [".ir"],
          rule_set: [
            "geosite-ir",
            "geoip-ir",
            "geosite-arvancloud",
            "geosite-derakcloud",
            "geosite-iranserver",
            "geosite-parspack"
          ],
          outbound: "direct"
        },
        {
          ip_is_private: true,
          outbound: "direct"
        }
      ],
      final: selectorTag,
      auto_detect_interface: true,
      default_domain_resolver: "dns-remote"
    },
    ntp: {
      enabled: true,
      server: "time.cloudflare.com",
      server_port: 123,
      domain_resolver: "dns-direct",
      interval: "30m"
    },
    experimental: {
      cache_file: {
        enabled: true,
        store_fakeip: true
      },
      clash_api: {
        external_controller: "127.0.0.1:9090",
        external_ui: "ui",
        default_mode: "Rule"
      }
    }
  };
  return JSON.stringify(config, null, 2);
}

// src/parsers/mihomo_builder.js
function formatProxyYaml(p) {
  if (!p || !p.server) return null;
  let proto = String(p.protocol || p.type || "vless").toLowerCase();
  if (proto === "v2ray" || proto === "proxy" || proto === "generic" || proto === "custom" || proto === "raw") {
    const ct = Number(p.configType || p.v2rayProfile?.configType);
    if (ct === 5) proto = "vless";
    else if (ct === 2) proto = "vmess";
    else if (ct === 4) proto = "trojan";
    else if (ct === 3) proto = "ss";
    else if (p.reality || p.publicKey) proto = "vless";
    else if (p.alterId !== void 0) proto = "vmess";
    else if (p.password && !p.uuid && !p.cipher) proto = "trojan";
    else if (p.cipher) proto = "ss";
    else proto = "vless";
  }
  const name = removeControlChars(p.name || `${proto.toUpperCase()}-${p.server}`);
  const escapedName = JSON.stringify(name);
  const server = String(p.server || "").trim().replace(/^\\[|\\]$/g, "");
  const port = parseInt(p.serverPort || p.port || 443, 10);
  const net = String(p.network || p.net || "tcp").toLowerCase();
  const tls = p.tls || p.security === "tls" || p.reality || p.security === "reality";
  let rawSni = p.sni || p.host || p.servername || "";
  let cleanSni = String(rawSni || "").trim().replace(/^\\[|\\]$/g, "");
  if (/^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(cleanSni) || cleanSni.includes(":")) {
    cleanSni = "";
  }
  if (!cleanSni && server && !/^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/.test(server) && !server.includes(":")) {
    cleanSni = server;
  }
  const sni = cleanSni;
  const lines = [];
  lines.push(`  - name: ${escapedName}`);
  lines.push(`    type: ${proto === "shadowsocks" ? "ss" : proto === "shadowsocksr" ? "ssr" : proto}`);
  lines.push(`    server: "${server}"`);
  lines.push(`    port: ${port}`);
  if (proto === "vless") {
    const uuid = p.uuid || p.password || "";
    if (!uuid) return null;
    lines.push(`    uuid: ${uuid}`);
    if (net === "tcp" && p.flow && String(p.flow).toLowerCase().includes("vision")) {
      lines.push(`    flow: xtls-rprx-vision`);
    }
    const isXhttp = net === "xhttp" || net === "splithttp";
    const isHttpUpgrade = net === "httpupgrade";
    if (isXhttp) {
      lines.push(`    network: xhttp`);
    } else if (isHttpUpgrade) {
      lines.push(`    network: ws`);
    } else {
      lines.push(`    network: ${["ws", "grpc", "http", "h2"].includes(net) ? net : "tcp"}`);
    }
    lines.push(`    tls: ${tls ? "true" : "false"}`);
    lines.push(`    udp: true`);
    if (p.encryption && p.encryption !== "none") {
      if (!p.fingerprint && (p.encryption.includes("mlkem") || p.encryption.includes("rtt") || p.encryption.includes("chrome") || p.encryption.includes("native"))) {
        p.fingerprint = p.encryption;
      }
    }
    if (tls && sni) lines.push(`    servername: "${sni}"`);
    const validUtlsSet = new Set(["chrome", "firefox", "safari", "ios", "android", "edge", "360", "qq", "random", "randomized"]);
    const rawVlessFp = String(p.fingerprint || "").toLowerCase().trim();
    const vlessFp = validUtlsSet.has(rawVlessFp) ? rawVlessFp : ((rawVlessFp || p.reality || p.security === "reality") ? "chrome" : "");
    if (vlessFp) lines.push(`    client-fingerprint: ${vlessFp}`);
    if (tls && p.alpn && !(p.reality || p.security === "reality")) {
      const alpnArr = Array.isArray(p.alpn) ? p.alpn : String(p.alpn).split(",").map((a) => a.trim()).filter(Boolean);
      if (alpnArr.length) {
        lines.push(`    alpn:`);
        alpnArr.forEach((a) => lines.push(`      - ${a}`));
      }
    }
    if (p.reality || p.security === "reality") {
      const cleanPk = String(p.publicKey || "").trim().replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
      if (cleanPk) {
        lines.push(`    reality-opts:`);
        lines.push(`      public-key: "${cleanPk}"`);
        if (p.shortId && String(p.shortId).trim()) lines.push(`      short-id: "${String(p.shortId).trim()}"`);
        if (p.spiderX || p["spider-x"]) lines.push(`      spider-x: "${String(p.spiderX || p["spider-x"]).trim()}"`);
        if (p.supportX25519mlkem768 || p["support-x25519mlkem768"] || p["reality-opts"]?.["support-x25519mlkem768"]) {
          lines.push(`      support-x25519mlkem768: true`);
        }
      }
    }
    if (isXhttp) {
      let xPath = p.path || "/";
      xPath = xPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    xhttp-opts:`);
      lines.push(`      path: "${xPath}"`);
      if (p.host && String(p.host).trim()) lines.push(`      host: "${String(p.host).trim()}"`);
      lines.push(`      mode: "${p.mode || "auto"}"`);
      const xPad = p.xPaddingBytes || p["x-padding-bytes"] || p.x_padding_bytes || p.extra?.xPaddingBytes || p.extra?.x_padding_bytes;
      if (xPad && String(xPad).trim()) lines.push(`      x-padding-bytes: "${String(xPad).trim()}"`);
      const xMaxBuf = p.maxReceiveBufferPerStream || p["max-receive-buffer-per-stream"] || p["xhttp-opts"]?.["max-receive-buffer-per-stream"];
      if (xMaxBuf && Number(xMaxBuf) > 0) lines.push(`      max-receive-buffer-per-stream: ${Math.floor(Number(xMaxBuf))}`);
    } else if (isHttpUpgrade) {
      let wsPath = p.path || "/";
      wsPath = wsPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    ws-opts:`);
      lines.push(`      path: "${wsPath}"`);
      if (p.host && String(p.host).trim()) {
        lines.push(`      headers:`);
        lines.push(`        Host: ${String(p.host).trim()}`);
      }
      lines.push(`      v2ray-http-upgrade: true`);
    } else if (net === "ws") {
      let wsPath = p.path || "/";
      wsPath = wsPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    ws-opts:`);
      lines.push(`      path: "${wsPath}"`);
      if (p.host && String(p.host).trim()) {
        lines.push(`      headers:`);
        lines.push(`        Host: ${String(p.host).trim()}`);
      }
    } else if (net === "grpc" && p.serviceName && String(p.serviceName).trim()) {
      lines.push(`    grpc-opts:`);
      lines.push(`      grpc-service-name: "${String(p.serviceName).trim()}"`);
    }
  } else if (proto === "vmess") {
    const uuid = p.uuid || p.password || "";
    if (!uuid) return null;
    lines.push(`    uuid: ${uuid}`);
    lines.push(`    alterId: ${p.alterId ?? 0}`);
    const validVmessCiphers = /* @__PURE__ */ new Set(["auto", "aes-128-gcm", "chacha20-poly1305", "none", "zero"]);
    let vmessCipher = "auto";
    if (p.cipher && validVmessCiphers.has(String(p.cipher).toLowerCase())) {
      vmessCipher = String(p.cipher).toLowerCase();
    } else if (p.security && validVmessCiphers.has(String(p.security).toLowerCase())) {
      vmessCipher = String(p.security).toLowerCase();
    }
    lines.push(`    cipher: ${vmessCipher}`);
    const isXhttp = net === "xhttp" || net === "splithttp";
    const isHttpUpgrade = net === "httpupgrade";
    if (isXhttp) {
      lines.push(`    network: xhttp`);
    } else if (isHttpUpgrade) {
      lines.push(`    network: ws`);
    } else {
      lines.push(`    network: ${net === "ws" ? "ws" : net === "grpc" ? "grpc" : "tcp"}`);
    }
    const vmessTls = Boolean(tls || p.security === "tls");
    lines.push(`    tls: ${vmessTls ? "true" : "false"}`);
    lines.push(`    udp: true`);
    if (vmessTls && sni) lines.push(`    servername: "${sni}"`);
    if (vmessTls && (p.skipCertVerify || p.insecure)) lines.push(`    skip-cert-verify: true`);
    if (vmessTls && p.fingerprint && String(p.fingerprint).trim()) {
      const vmFp = String(p.fingerprint).toLowerCase().trim();
      const safeVmFp = ["chrome", "firefox", "safari", "ios", "android", "edge", "360", "qq", "random", "randomized"].includes(vmFp) ? vmFp : "chrome";
      lines.push(`    client-fingerprint: ${safeVmFp}`);
    }
    if (vmessTls && p.alpn) {
      const alpnArr = Array.isArray(p.alpn) ? p.alpn : String(p.alpn).split(",").map((a) => a.trim()).filter(Boolean);
      if (alpnArr.length) {
        lines.push(`    alpn:`);
        alpnArr.forEach((a) => lines.push(`      - ${a}`));
      }
    }
    if (isXhttp) {
      let xPath = p.path || "/";
      xPath = xPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    xhttp-opts:`);
      lines.push(`      path: "${xPath}"`);
      if (p.host && String(p.host).trim()) lines.push(`      host: "${String(p.host).trim()}"`);
      lines.push(`      mode: "${p.mode || "auto"}"`);
      const xPad = p.xPaddingBytes || p["x-padding-bytes"] || p.x_padding_bytes || p.extra?.xPaddingBytes || p.extra?.x_padding_bytes;
      if (xPad && String(xPad).trim()) lines.push(`      x-padding-bytes: "${String(xPad).trim()}"`);
      const xMaxBuf = p.maxReceiveBufferPerStream || p["max-receive-buffer-per-stream"] || p["xhttp-opts"]?.["max-receive-buffer-per-stream"];
      if (xMaxBuf && Number(xMaxBuf) > 0) lines.push(`      max-receive-buffer-per-stream: ${Math.floor(Number(xMaxBuf))}`);
    } else if (isHttpUpgrade) {
      let wsPath = p.path || "/";
      wsPath = wsPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    ws-opts:`);
      lines.push(`      path: "${wsPath}"`);
      if (p.host && String(p.host).trim()) {
        lines.push(`      headers:`);
        lines.push(`        Host: ${String(p.host).trim()}`);
      }
      lines.push(`      v2ray-http-upgrade: true`);
    } else if (net === "ws") {
      let wsPath = p.path || "/";
      wsPath = wsPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    ws-opts:`);
      lines.push(`      path: "${wsPath}"`);
      if (p.host && String(p.host).trim()) {
        lines.push(`      headers:`);
        lines.push(`        Host: ${String(p.host).trim()}`);
      }
    } else if (net === "grpc" && p.serviceName && String(p.serviceName).trim()) {
      lines.push(`    grpc-opts:`);
      lines.push(`      grpc-service-name: "${String(p.serviceName).trim()}"`);
    }
  } else if (proto === "trojan") {
    const pass = p.password || p.uuid || "";
    if (!pass) return null;
    lines.push(`    password: ${JSON.stringify(String(pass))}`);
    const isXhttp = net === "xhttp" || net === "splithttp";
    const isHttpUpgrade = net === "httpupgrade";
    if (isXhttp) {
      lines.push(`    network: xhttp`);
    } else if (isHttpUpgrade) {
      lines.push(`    network: ws`);
    } else {
      lines.push(`    network: ${net === "ws" ? "ws" : net === "grpc" ? "grpc" : "tcp"}`);
    }
    lines.push(`    udp: true`);
    if (sni) lines.push(`    sni: "${sni}"`);
    if (p.skipCertVerify || p.insecure) lines.push(`    skip-cert-verify: true`);
    if (p.fingerprint && String(p.fingerprint).trim()) {
      const trFp = String(p.fingerprint).toLowerCase().trim();
      const safeTrFp = ["chrome", "firefox", "safari", "ios", "android", "edge", "360", "qq", "random", "randomized"].includes(trFp) ? trFp : "chrome";
      lines.push(`    client-fingerprint: ${safeTrFp}`);
    }
    if (p.alpn) {
      const alpnArr = Array.isArray(p.alpn) ? p.alpn : String(p.alpn).split(",").map((a) => a.trim()).filter(Boolean);
      if (alpnArr.length) {
        lines.push(`    alpn:`);
        alpnArr.forEach((a) => lines.push(`      - ${a}`));
      }
    }
    if (isXhttp) {
      let xPath = p.path || "/";
      xPath = xPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    xhttp-opts:`);
      lines.push(`      path: "${xPath}"`);
      if (p.host && String(p.host).trim()) lines.push(`      host: "${String(p.host).trim()}"`);
      lines.push(`      mode: "${p.mode || "auto"}"`);
      const xPad = p.xPaddingBytes || p["x-padding-bytes"] || p.x_padding_bytes || p.extra?.xPaddingBytes || p.extra?.x_padding_bytes;
      if (xPad && String(xPad).trim()) lines.push(`      x-padding-bytes: "${String(xPad).trim()}"`);
      const xMaxBuf = p.maxReceiveBufferPerStream || p["max-receive-buffer-per-stream"] || p["xhttp-opts"]?.["max-receive-buffer-per-stream"];
      if (xMaxBuf && Number(xMaxBuf) > 0) lines.push(`      max-receive-buffer-per-stream: ${Math.floor(Number(xMaxBuf))}`);
    } else if (isHttpUpgrade) {
      let wsPath = p.path || "/";
      wsPath = wsPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    ws-opts:`);
      lines.push(`      path: "${wsPath}"`);
      lines.push(`      v2ray-http-upgrade: true`);
    } else if (net === "ws") {
      let wsPath = p.path || "/";
      wsPath = wsPath.replace(/%(?![\\da-fA-F]{2})/g, "%25");
      lines.push(`    ws-opts:`);
      lines.push(`      path: "${wsPath}"`);
    }
  } else if (proto === "shadowsocks" || proto === "ss") {
    let cipher = p.method || p.cipher || "aes-128-gcm";
    if (cipher === "chacha20") cipher = "chacha20-ietf-poly1305";
    let pass = String(p.password || p.secret || "");
    if (!pass) return null;
    if (cipher.includes("2022-")) {
      const targetLen = cipher.includes("256") || cipher.includes("chacha20") ? 32 : 16;
      let buf;
      try {
        buf = Buffer.from(pass, "base64");
        if (buf.length !== targetLen) {
          buf = Buffer.from(pass);
        }
      } catch {
        buf = Buffer.from(pass);
      }
      if (buf.length !== targetLen) {
        cipher = "aes-128-gcm";
      } else {
        pass = buf.toString("base64");
      }
    }
    lines.push(`    cipher: ${cipher}`);
    lines.push(`    password: ${JSON.stringify(pass)}`);
    lines.push(`    udp: true`);
  } else if (proto === "shadowsocksr" || proto === "ssr") {
    lines.push(`    cipher: ${p.method || p.cipher || "aes-128-gcm"}`);
    lines.push(`    password: ${JSON.stringify(String(p.password || ""))}`);
    lines.push(`    protocol: ${p.ssrProtocol || "origin"}`);
    lines.push(`    obfs: ${p.obfs || "plain"}`);
    lines.push(`    udp: true`);
    if (p.protocolParam) lines.push(`    protocol-param: ${p.protocolParam}`);
    if (p.obfsParam) lines.push(`    obfs-param: ${p.obfsParam}`);
  } else if (proto === "hysteria2" || proto === "hy2") {
    const pass = p.password || p.auth;
    if (!pass) return null;
    lines.push(`    password: ${JSON.stringify(String(pass))}`);
    if (sni) lines.push(`    sni: "${sni}"`);
    if (p.insecure || p.skipCertVerify) lines.push(`    skip-cert-verify: true`);
    const obfsPass = p.obfsPassword || p["obfs-password"] || p.obfs_password;
    if (p.obfs && obfsPass && String(obfsPass).trim()) {
      lines.push(`    obfs: ${p.obfs}`);
      lines.push(`    obfs-password: ${JSON.stringify(String(obfsPass).trim())}`);
    }
    if (Array.isArray(p.alpn) && p.alpn.length) {
      lines.push(`    alpn:`);
      p.alpn.forEach((a) => lines.push(`      - ${a}`));
    }
    if (p.ports || p.mport) {
      lines.push(`    ports: ${JSON.stringify(String(p.ports || p.mport))}`);
      if (p.hopInterval || p["hop-interval"]) lines.push(`    hop-interval: ${p.hopInterval || p["hop-interval"]}`);
    }
  } else if (proto === "hysteria") {
    lines.push(`    protocol: ${p.protocolParam || "udp"}`);
    lines.push(`    up: "${p.up || "50 Mbps"}"`);
    lines.push(`    down: "${p.down || "100 Mbps"}"`);
    if (p.auth_str) lines.push(`    auth_str: "${p.auth_str}"`);
    if (sni) lines.push(`    sni: "${sni}"`);
    if (p.insecure) lines.push(`    skip-cert-verify: true`);
  } else if (proto === "tuic") {
    const uuid = p.uuid || p.password || p.token;
    if (!uuid) return null;
    lines.push(`    uuid: ${uuid}`);
    lines.push(`    password: ${JSON.stringify(String(p.password || uuid))}`);
    lines.push(`    congestion-controller: ${p.congestion_control || "bbr"}`);
    lines.push(`    udp-relay-mode: ${p.udp_relay_mode || "native"}`);
    lines.push(`    reduce-rtt: true`);
    lines.push(`    disable-sni: true`);
    if (sni) lines.push(`    sni: "${sni}"`);
  } else if (proto === "wireguard" || proto === "wg") {
    const privKey = p.privateKey || p.secretKey;
    let pubKey = p.publicKey || p.peerPublicKey;
    if (!privKey) return null;
    if (!pubKey) {
      pubKey = DEFAULT_WARP_PUBKEY;
    }
    const cleanIp = String(p.localAddress || p.ip || p.address || "172.16.0.2").split(",")[0].split("/")[0].trim();
    lines.push(`    ip: ${cleanIp || "172.16.0.2"}`);
    const rawIpv6 = p.ipv6 || String(p.localAddress || p.address || "").split(",").map((s) => s.trim()).find((s) => s.includes(":"));
    if (rawIpv6) {
      lines.push(`    ipv6: ${rawIpv6.split("/")[0].trim()}`);
    }
    lines.push(`    private-key: ${privKey}`);
    lines.push(`    public-key: ${pubKey}`);
    const cleanPsk = String(p.presharedKey || p.psk || "").trim();
    if (cleanPsk) lines.push(`    preshared-key: ${cleanPsk}`);
    if (p.reserved) {
      const resArr = Array.isArray(p.reserved) ? p.reserved : String(p.reserved).split(",").map((x2) => parseInt(x2.trim(), 10)).filter((n) => !isNaN(n));
      if (resArr.length > 0) lines.push(`    reserved: [${resArr.join(", ")}]`);
    }
    lines.push(`    allowed-ips:`);
    lines.push(`      - "0.0.0.0/0"`);
    lines.push(`      - "::/0"`);
    lines.push(`    udp: true`);
    lines.push(`    remote-dns-resolve: true`);
    lines.push(`    mtu: ${p.mtu || 1420}`);
    if (p.keepalive || p.persistentKeepalive) {
      lines.push(`    persistent-keepalive: ${p.keepalive || p.persistentKeepalive}`);
    }
    if (p.amneziaConfig || p.amneziaOptions || p.amneziaWG || p.awg) {
      const awg = p.amneziaConfig || p.amneziaOptions || p.amneziaWG || p.awg;
      lines.push(`    amnezia-wg-option:`);
      if (awg.jc !== void 0) lines.push(`      jc: ${awg.jc}`);
      if (awg.jmin !== void 0) lines.push(`      jmin: ${awg.jmin}`);
      if (awg.jmax !== void 0) lines.push(`      jmax: ${awg.jmax}`);
      if (awg.s1 !== void 0) lines.push(`      s1: ${awg.s1}`);
      if (awg.s2 !== void 0) lines.push(`      s2: ${awg.s2}`);
      if (awg.s3 !== void 0) lines.push(`      s3: ${awg.s3}`);
      if (awg.s4 !== void 0) lines.push(`      s4: ${awg.s4}`);
      if (awg.h1 !== void 0) lines.push(`      h1: ${awg.h1}`);
      if (awg.h2 !== void 0) lines.push(`      h2: ${awg.h2}`);
      if (awg.h3 !== void 0) lines.push(`      h3: ${awg.h3}`);
      if (awg.h4 !== void 0) lines.push(`      h4: ${awg.h4}`);
    }
  } else if (proto === "openvpn") {
    const hasUserPass = Boolean(p.username && p.password);
    const hasCertKey = Boolean(p.cert && p.key);
    if (!hasUserPass && !hasCertKey) {
      return null;
    }
    if (hasUserPass) {
      lines.push(`    username: ${JSON.stringify(String(p.username))}`);
      lines.push(`    password: ${JSON.stringify(String(p.password))}`);
    }
    if (hasCertKey) {
      lines.push(`    certificate: ${JSON.stringify(String(p.cert))}`);
      lines.push(`    private-key: ${JSON.stringify(String(p.key))}`);
    }
    if (p.ca) {
      lines.push(`    ca: ${JSON.stringify(String(p.ca))}`);
    }
  } else if (proto === "snell") {
    const psk = String(p.psk || p.password || "").trim();
    const ver = parseInt(p.version, 10) || 2;
    lines.push(`    version: ${ver}`);
    lines.push(`    psk: ${JSON.stringify(psk)}`);
    if (ver === 6) {
      if (p.mode && ["default", "unshaped", "unsafe-raw"].includes(p.mode)) {
        lines.push(`    mode: ${p.mode}`);
      }
      if (p.userkey) {
        lines.push(`    userkey: ${JSON.stringify(String(p.userkey))}`);
      }
    } else {
      if (p.obfs) {
        lines.push(`    obfs-opts:`);
        lines.push(`      mode: ${p.obfs}`);
        if (p.host || p.obfsHost) {
          lines.push(`      host: "${p.host || p.obfsHost}"`);
        }
      }
    }
    if (p.udp !== false) lines.push(`    udp: true`);
    if (p.reuse) lines.push(`    reuse: true`);
  } else if (proto === "socks5" || proto === "socks") {
    if (p.username) lines.push(`    username: ${JSON.stringify(String(p.username))}`);
    if (p.password) lines.push(`    password: ${JSON.stringify(String(p.password))}`);
  } else if (proto === "http" || proto === "https") {
    lines.push(`    tls: ${p.tls ? "true" : "false"}`);
    if (p.username) lines.push(`    username: ${JSON.stringify(String(p.username))}`);
    if (p.password) lines.push(`    password: ${JSON.stringify(String(p.password))}`);
  } else if (proto === "ssh") {
    lines.push(`    username: ${JSON.stringify(p.username || p.user || "root")}`);
    if (p.password) lines.push(`    password: ${JSON.stringify(p.password)}`);
    if (p.privateKey || p["private-key"]) lines.push(`    private-key: ${JSON.stringify(p.privateKey || p["private-key"])}`);
    if (p.privateKeyPassphrase || p["private-key-passphrase"]) lines.push(`    private-key-passphrase: ${JSON.stringify(p.privateKeyPassphrase || p["private-key-passphrase"])}`);
    if (p.hostKey || p["host-key"]) {
      lines.push(`    host-key:`);
      const hks = Array.isArray(p.hostKey || p["host-key"]) ? p.hostKey || p["host-key"] : [p.hostKey || p["host-key"]];
      hks.forEach((hk) => lines.push(`      - ${JSON.stringify(hk)}`));
    }
  } else if (proto === "shadowtls") {
    lines.push(`    password: ${JSON.stringify(p.password || "")}`);
    lines.push(`    version: ${p.version || 3}`);
  } else if (proto === "anytls") {
    lines.push(`    password: ${JSON.stringify(String(p.password || ""))}`);
    if (sni) lines.push(`    sni: ${JSON.stringify(sni)}`);
    if (p.fingerprint) {
      const atFp = String(p.fingerprint).toLowerCase().trim();
      const safeAtFp = ["chrome", "firefox", "safari", "ios", "android", "edge", "360", "qq", "random", "randomized"].includes(atFp) ? atFp : "chrome";
      lines.push(`    client-fingerprint: ${safeAtFp}`);
    }
    if (p.skipCertVerify || p.insecure) lines.push(`    skip-cert-verify: true`);
    if (Array.isArray(p.alpn) && p.alpn.length) {
      lines.push(`    alpn:`);
      p.alpn.forEach((a) => lines.push(`      - ${JSON.stringify(a)}`));
    }
    if (p.idleSessionCheckInterval) lines.push(`    idle-session-check-interval: ${parseInt(p.idleSessionCheckInterval, 10) || 30}`);
    if (p.idleSessionTimeout) lines.push(`    idle-session-timeout: ${parseInt(p.idleSessionTimeout, 10) || 30}`);
    if (p.minIdleSession) lines.push(`    min-idle-session: ${parseInt(p.minIdleSession, 10) || 0}`);
    if (p.clientMetadata) lines.push(`    client-metadata: ${JSON.stringify(p.clientMetadata)}`);
  } else if (proto === "naive") {
    if (p.username) lines.push(`    username: ${JSON.stringify(p.username)}`);
    lines.push(`    password: ${JSON.stringify(String(p.password || ""))}`);
    if (p.protocol && ["https", "http", "quic"].includes(String(p.protocol).toLowerCase())) {
      lines.push(`    protocol: ${String(p.protocol).toLowerCase()}`);
    }
    if (sni) lines.push(`    sni: ${JSON.stringify(sni)}`);
    if (p.udp) lines.push(`    udp: true`);
    if (p.udpOverTcp || p["udp-over-tcp"]) {
      lines.push(`    udp-over-tcp: true`);
      const uotVer = p.udpOverTcpVersion || p["udp-over-tcp-version"];
      if (uotVer === 1 || uotVer === 2) lines.push(`    udp-over-tcp-version: ${uotVer}`);
    }
    const ech = p.echOpts || p["ech-opts"];
    if (ech && typeof ech === "object" && ech.enable) {
      lines.push(`    ech-opts:`);
      lines.push(`      enable: true`);
      if (ech.config) lines.push(`      config: ${JSON.stringify(String(ech.config))}`);
      if (ech["query-server-name"] || ech.queryServerName) {
        lines.push(`      query-server-name: ${JSON.stringify(String(ech["query-server-name"] || ech.queryServerName))}`);
      }
    }
    if (p.idleTimeout || p["idle-timeout"]) lines.push(`    idle-timeout: ${parseInt(p.idleTimeout || p["idle-timeout"], 10)}`);
    if (p.tunnelTimeout || p["tunnel-timeout"]) lines.push(`    tunnel-timeout: ${parseInt(p.tunnelTimeout || p["tunnel-timeout"], 10)}`);
    if (p.insecureConcurrency || p["insecure-concurrency"]) lines.push(`    insecure-concurrency: ${parseInt(p.insecureConcurrency || p["insecure-concurrency"], 10)}`);
    if (p.extraHeaders || p["extra-headers"]) lines.push(`    extra-headers: ${JSON.stringify(String(p.extraHeaders || p["extra-headers"]))}`);
  } else if (proto === "tailscale" || proto === "tailcat") {
    if (p.authKey) lines.push(`    auth-key: ${JSON.stringify(p.authKey)}`);
    const advTags = p.advertiseTags || p["advertise-tags"];
    if (advTags) {
      const tagsArr = Array.isArray(advTags) ? advTags : String(advTags).split(",").map((t) => t.trim()).filter(Boolean);
      if (tagsArr.length) {
        lines.push(`    advertise-tags:`);
        tagsArr.forEach((t) => lines.push(`      - ${JSON.stringify(String(t))}`));
      }
    }
  } else if (proto === "shadowquic") {
    if (p.password) lines.push(`    password: ${JSON.stringify(p.password)}`);
    if (sni) lines.push(`    sni: ${JSON.stringify(sni)}`);
  } else if (proto === "trusttunnel") {
    if (p.username) lines.push(`    username: ${JSON.stringify(p.username)}`);
    if (p.password) lines.push(`    password: ${JSON.stringify(p.password)}`);
  } else if (proto === "sudoku") {
    const sKey = p.key || p.password || "";
    const serverKey = p.serverKey || p["server-key"] || "";
    if (sKey) lines.push(`    key: ${JSON.stringify(String(sKey))}`);
    if (serverKey) {
      lines.push(`    server-key: ${JSON.stringify(String(serverKey))}`);
      const pRate = p.paddingRate ?? p["padding-rate"];
      if (pRate !== void 0) lines.push(`    padding-rate: ${Number(pRate)}`);
      if (p.udpMode || p["udp-mode"]) lines.push(`    udp-mode: ${JSON.stringify(String(p.udpMode || p["udp-mode"]))}`);
      if (p.conns !== void 0) lines.push(`    conns: ${parseInt(p.conns, 10) || 2}`);
      const tt = p.tableType || p["table-type"];
      if (tt && ["prefer_ascii", "prefer_entropy"].includes(tt)) lines.push(`    table-type: ${tt}`);
    } else {
      if (p.aeadMethod || p["aead-method"]) lines.push(`    aead-method: ${p.aeadMethod || p["aead-method"]}`);
      if (p.paddingMin !== void 0 || p["padding-min"] !== void 0) lines.push(`    padding-min: ${parseInt(p.paddingMin ?? p["padding-min"], 10)}`);
      if (p.paddingMax !== void 0 || p["padding-max"] !== void 0) lines.push(`    padding-max: ${parseInt(p.paddingMax ?? p["padding-max"], 10)}`);
      const pRate = p.paddingRate ?? p["padding-rate"];
      if (pRate !== void 0) lines.push(`    padding-rate: ${Number(pRate)}`);
      const tt = p.tableType || p["table-type"];
      if (tt) lines.push(`    table-type: ${tt}`);
      if (p.multiplex) lines.push(`    multiplex: ${JSON.stringify(String(p.multiplex))}`);
    }
    const hm = p.httpmask;
    if (hm && typeof hm === "object") {
      lines.push(`    httpmask:`);
      lines.push(`      disable: ${hm.disable ? "true" : "false"}`);
      if (!serverKey && hm.mode) lines.push(`      mode: ${hm.mode}`);
      if (hm.tls !== void 0) lines.push(`      tls: ${hm.tls ? "true" : "false"}`);
      if (hm.host !== void 0) lines.push(`      host: ${JSON.stringify(String(hm.host))}`);
      if (!serverKey && hm["path-root"]) lines.push(`      path-root: ${JSON.stringify(String(hm["path-root"]))}`);
    }
    if (sni) lines.push(`    sni: ${JSON.stringify(sni)}`);
  } else if (proto === "mieru") {
    if (p.username) lines.push(`    username: ${JSON.stringify(p.username)}`);
    if (p.password) lines.push(`    password: ${JSON.stringify(p.password)}`);
  } else if (proto === "easytier") {
    if (p.networkSecret) lines.push(`    network-secret: ${JSON.stringify(p.networkSecret)}`);
  } else if (proto === "masque") {
    const rawPrivKey = p.privateKey || p["private-key"];
    if (!rawPrivKey) return null;
    const privKey = normalizeEcPrivateKey(String(rawPrivKey));
    let pubKey = p.publicKey || p["public-key"];
    if (!pubKey || String(pubKey).trim() === "") {
      pubKey = DEFAULT_MASQUE_WARP_PUBKEY;
    }
    lines.push(`    network: ${p.network || "h2"}`);
    if (sni) lines.push(`    sni: ${JSON.stringify(sni)}`);
    lines.push(`    private-key: ${JSON.stringify(String(privKey))}`);
    lines.push(`    public-key: ${JSON.stringify(String(pubKey))}`);
    const cleanIp = String(p.ip || p.localAddress || p.address || "172.16.0.2").split(",")[0].split("/")[0].trim();
    lines.push(`    ip: ${cleanIp || "172.16.0.2"}`);
    const rawIpv6 = p.ipv6 || String(p.localAddress || p.address || "").split(",").map((s) => s.trim()).find((s) => s.includes(":"));
    if (rawIpv6) {
      lines.push(`    ipv6: ${rawIpv6.split("/")[0].trim()}`);
    }
    if (p.mtu) lines.push(`    mtu: ${p.mtu}`);
    if (p.keepalive || p.persistentKeepalive) {
      lines.push(`    persistent-keepalive: ${p.keepalive || p.persistentKeepalive}`);
    }
    if (p.skipCertVerify || p.insecure) lines.push(`    skip-cert-verify: true`);
    lines.push(`    udp: ${p.udp !== false ? "true" : "false"}`);
    lines.push(`    remote-dns-resolve: ${p.remoteDnsResolve !== false ? "true" : "false"}`);
    const dnsList = Array.isArray(p.dns) ? p.dns : typeof p.dns === "string" ? [p.dns] : ["1.1.1.1", "1.0.0.1"];
    lines.push(`    dns: [${dnsList.map((d) => `'${d}'`).join(", ")}]`);
  }
  return lines.join("\n");
}
var HEADER_BLOCK = 'unified-delay: true\ntcp-concurrent: true\nfind-process-mode: strict\nprofile:\n  store-selected: true\n  store-fake-ip: true\nport: 7892\nsocks-port: 7891\nmixed-port: 7890\nallow-lan: true\nmode: rule\nlog-level: warning\nexternal-controller: "0.0.0.0:9090"\nsecret: ""\nipv6: true\ndns:\n  enable: true\n  listen: 0.0.0.0:53\n  ipv6: false\n  prefer-h3: false\n  cache-algorithm: arc\n  use-hosts: true\n  use-system-hosts: true\n  respect-rules: false\n\n  enhanced-mode: fake-ip\n  fake-ip-range: 198.18.0.1/16\n  fake-ip-filter-mode: blacklist\n\n  fake-ip-filter:\n    - "geosite:private"\n    - "+.lan"\n    - "+.localdomain"\n    - "+.invalid"\n    - "+.localhost"\n    - "+.test"\n    - "+.local"\n    - "+.home.arpa"\n    - "+.arpa"\n    - "+.ir"\n\n    - "time.*.com"\n    - "time.*.gov"\n    - "time.*.apple.com"\n    - "ntp.*.com"\n    - "+.pool.ntp.org"\n    - "+.ntp.org"\n    - "time.asis.io"\n    - "time.windows.com"\n    - "time.apple.com"\n\n    - "connectivitycheck.gstatic.com"\n    - "connectivitycheck.android.com"\n    - "clients3.google.com"\n    - "captive.apple.com"\n    - "+.msftconnecttest.com"\n    - "+.msftncsi.com"\n    - "www.msftncsi.com"\n    - "dns.msftncsi.com"\n\n    - "router.asus.com"\n    - "tplinkwifi.net"\n    - "tplinkrepeater.net"\n    - "tplinkap.net"\n    - "routerlogin.net"\n    - "routerlogin.com"\n    - "melogin.cn"\n    - "falogin.cn"\n    - "tendawifi.com"\n    - "leike.cc"\n    - "miwifi.com"\n    - "goforward.link"\n    - "+.plex.direct"\n\n  nameserver-policy:\n    "geosite:private": system\n    "+.arpa": system\n    "+.lan": system\n    "+.local": system\n    "+.home.arpa": system\n\n    "router.asus.com": system\n    "tplinkwifi.net": system\n    "tplinkrepeater.net": system\n    "tplinkap.net": system\n    "routerlogin.net": system\n    "routerlogin.com": system\n    "melogin.cn": system\n    "falogin.cn": system\n    "tendawifi.com": system\n    "leike.cc": system\n    "miwifi.com": system\n    "goforward.link": system\n\n  default-nameserver:\n    - tcp://1.1.1.1\n    - tcp://8.8.8.8\n    - 1.1.1.1\n    - 8.8.8.8\n    - 9.9.9.9\n    - tcp://1.0.0.1\n    - tcp://8.8.4.4\n    - tcp://9.9.9.9\n    - tcp://149.112.112.112\n    - tcp://208.67.222.222\n    - tcp://208.67.220.220\n\n  nameserver:\n    - "https://freedns.controld.com/p2#\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n\n  fallback:\n    - "https://dns.adguard-dns.com/dns-query#\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n\n  fallback-lazy-query: true\n\n  fallback-filter:\n    geoip: false\n    ipcidr:\n      - 10.10.34.34/32\n      - 10.10.34.35/32\n      - 10.10.34.36/32\n      - 127.0.0.1/32\n      - 240.0.0.0/4\n\n  proxy-server-nameserver:\n    - tcp://1.1.1.1\n    - tcp://8.8.8.8\n    - tcp://9.9.9.9\n    - 1.1.1.1\n    - 8.8.8.8\n    - 9.9.9.9\n    - tcp://1.0.0.1\n    - tcp://8.8.4.4\n    - tcp://149.112.112.112\n    - tcp://208.67.222.222\n    - tcp://208.67.220.220\n\n\n  direct-nameserver:\n    - 78.157.42.100\n    - 78.157.42.101\n    - tcp://78.157.42.100\n    - tcp://78.157.42.101\n\n  direct-nameserver-follow-policy: true\n\nsniffer:\n  enable: true\n  force-dns-mapping: false\n  parse-pure-ip: false\n  override-destination: true\n\n  sniff:\n    HTTP:\n      ports:\n        - 80\n        - 8080-8880\n      override-destination: true\n\n    TLS:\n      ports:\n        - 443\n        - 8443\n\n    QUIC:\n      ports:\n        - 443\n        - 8443\n\ntun:\n  enable: true\n  stack: mips\n\n  dns-mode: hijack\n\n  dns-hijack:\n    - any:53\n    - tcp://any:53\n\n  auto-route: true\n  auto-detect-interface: true\n  strict-route: true\n\n  route-exclude-address:\n    - 10.0.0.0/8\n    - 172.16.0.0/12\n    - 192.168.0.0/16\n    - 127.0.0.0/8\n    - 169.254.0.0/16\n    - "::1/128"\n    - "fc00::/7"\n    - "fe80::/10"\n\nrule-providers:\n  DownloadManagers:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/DownloadManagers.yaml"\n    interval: 86400\n    path: "./ruleset/DownloadManagers.yaml"\n  Download:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/Download.yaml"\n    interval: 86400\n    path: "./ruleset/Download.yaml"\n  stremio:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/stremio.yaml"\n    interval: 86400\n    path: "./ruleset/stremio.yaml"\n  BanProgramAD:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/BanProgramAD.yaml"\n    interval: 86400\n    path: "./ruleset/BanProgramAD.yaml"\n  BanAD:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/BanAD.yaml"\n    interval: 86400\n    path: "./ruleset/BanAD.yaml"\n  PrivateTracker:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/PrivateTracker.yaml"\n    interval: 86400\n    path: "./ruleset/PrivateTracker.yaml"\n  category_public_tracker:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/generated/category-public-tracker.yaml"\n    interval: 86400\n    path: "./ruleset/category_public_tracker.yaml"\n  malware:\n    type: http\n    format: yaml\n    behavior: domain\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/malware.yaml"\n    interval: 86400\n    path: "./ruleset/malware.yaml"\n  phishing:\n    type: http\n    format: yaml\n    behavior: domain\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/phishing.yaml"\n    interval: 86400\n    path: "./ruleset/phishing.yaml"\n  cryptominers:\n    type: http\n    format: yaml\n    behavior: domain\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/cryptominers.yaml"\n    interval: 86400\n    path: "./ruleset/cryptominers.yaml"\n  warninglist:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/warning-list.yaml"\n    interval: 86400\n    path: "./ruleset/warninglist.yaml"\n  Ponzi:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/Ponzi.yaml"\n    interval: 86400\n    path: "./ruleset/Ponzi.yaml"\n  LiteAds:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/LiteAds.yaml"\n    interval: 86400\n    path: "./ruleset/LiteAds.yaml"\n  iran_ads:\n    type: http\n    behavior: domain\n    url: "https://github.com/bootmortis/iran-hosted-domains/releases/latest/download/clash_rules_ads.yaml"\n    interval: 86400\n    path: "./ruleset/iran_ads.yaml"\n  PersianBlocker:\n    type: http\n    behavior: domain\n    url: "https://github.com/MasterKia/iran-hosted-domains/releases/latest/download/clash_rules_ads.yaml"\n    interval: 86400\n    path: "./ruleset/PersianBlocker.yaml"\n  ads:\n    type: http\n    format: yaml\n    behavior: domain\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/category-ads-all.yaml"\n    interval: 86400\n    path: "./ruleset/ads.yaml"\n  BanEasyList:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/BanEasyList.yaml"\n    interval: 86400\n    path: "./ruleset/BanEasyList.yaml"\n  twitch:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/generated/twitch.yaml"\n    interval: 86400\n    path: "./ruleset/twitch.yaml"\n  telegram:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/generated/telegram.yaml"\n    interval: 86400\n    path: "./ruleset/telegram.yaml"\n  YouTube:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/YouTube.yaml"\n    interval: 86400\n    path: "./ruleset/YouTube.yaml"\n  youtube:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/generated/youtube.yaml"\n    interval: 86400\n    path: "./ruleset/youtube.yaml"\n  YouTubeMusic:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/YouTubeMusic.yaml"\n    interval: 86400\n    path: "./ruleset/YouTubeMusic.yaml"\n  Chotwitter:\n    type: http\n    format: yaml\n    behavior: ipcidr\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/twitter.yaml"\n    interval: 86400\n    path: "./ruleset/Chotwitter.yaml"\n  mihTwitter:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/Twitter.yaml"\n    interval: 86400\n    path: "./ruleset/mihTwitter.yaml"\n  Domtwitter:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/twitter.yaml"\n    interval: 86400\n    path: "./ruleset/Domtwitter.yaml"\n  DomainSpotify:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/spotify.yaml"\n    interval: 86400\n    path: "./ruleset/DomainSpotify.yaml"\n  mihspotify:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/Spotify.yaml"\n    interval: 86400\n    path: "./ruleset/mihSpotify.yaml"\n  instagram:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/instagram.yaml"\n    interval: 86400\n    path: "./ruleset/instagram.yaml"\n  Ai:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/Ai.yaml"\n    interval: 86400\n    path: "./ruleset/Ai.yaml"\n  category-ai:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/category-ai-!cn.yaml"\n    interval: 86400\n    path: "./ruleset/category-ai.yaml"\n  censor:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/main/censor.yaml"\n    interval: 86400\n    path: "./ruleset/censor.yaml"\n  apps:\n    type: http\n    format: yaml\n    behavior: classical\n    url: "https://github.com/chocolate4u/Iran-clash-rules/releases/latest/download/apps.yaml"\n    interval: 86400\n    path: "./ruleset/apps.yaml"\n  iran:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/main/iran.yaml"\n    interval: 86400\n    path: "./ruleset/iran.yaml"\n  arvancloud:\n    type: http\n    format: yaml\n    behavior: ipcidr\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/arvancloud.yaml"\n    interval: 86400\n    path: "./ruleset/arvancloud.yaml"\n  derakcloud:\n    type: http\n    format: yaml\n    behavior: ipcidr\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/derakcloud.yaml"\n    interval: 86400\n    path: "./ruleset/derakcloud.yaml"\n  iranserver:\n    type: http\n    format: yaml\n    behavior: ipcidr\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/iranserver.yaml"\n    interval: 86400\n    path: "./ruleset/iranserver.yaml"\n  parspack:\n    type: http\n    format: yaml\n    behavior: ipcidr\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/parspack.yaml"\n    interval: 86400\n    path: "./ruleset/parspack.yaml"\n  irasn:\n    type: http\n    format: yaml\n    behavior: classical\n    url: "https://raw.githubusercontent.com/Chocolate4U/Iran-clash-rules/release/irasn.yaml"\n    interval: 86400\n    path: "./ruleset/irasn.yaml"\n  ircidr:\n    type: http\n    format: yaml\n    behavior: ipcidr\n    url: "https://github.com/chocolate4u/Iran-clash-rules/releases/latest/download/ircidr.yaml"\n    interval: 86400\n    path: "./ruleset/ircidr.yaml"\n  ir:\n    type: http\n    format: yaml\n    behavior: domain\n    url: "https://github.com/chocolate4u/Iran-clash-rules/releases/latest/download/ir.yaml"\n    interval: 86400\n    path: "./ruleset/ir.yaml"\n  category_ir:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/generated/category-ir.yaml"\n    interval: 86400\n    path: "./ruleset/category_ir.yaml"\n  whatsapp:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/generated/whatsapp.yaml"\n    interval: 86400\n    path: "./ruleset/whatsapp.yaml"\n  steam:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/main/steam.yaml"\n    interval: 86400\n    path: "./ruleset/steam.yaml"\n  SteamRegionCheck:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/SteamRegionCheck.yaml"\n    interval: 86400\n    path: "./ruleset/SteamRegionCheck.yaml"\n  game:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/game.yaml"\n    interval: 86400\n    path: "./ruleset/game.yaml"\n  GameDownload:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/GameDownload.yaml"\n    interval: 86400\n    path: "./ruleset/GameDownload.yaml"\n  category-games:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/category-games.yaml"\n    interval: 86400\n    path: "./ruleset/category-games.yaml"\n  Xbox:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/mihomo_rule/refs/heads/main/list/Xbox.yaml"\n    interval: 86400\n    path: "./ruleset/Xbox.yaml"\n  discord:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/discord.yaml"\n    interval: 86400\n    path: "./ruleset/discord.yaml"\n  xiaomi_white_list:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/xiaomi_white_list.yaml"\n    interval: 86400\n    path: "./ruleset/xiaomi_white_list.yaml"\n  xiaomi_block_list:\n    type: http\n    format: yaml\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/xiaomi_block_list.yaml"\n    interval: 86400\n    path: "./ruleset/xiaomi_block_list.yaml"\n  windows:\n    type: http\n    behavior: classical\n    url: "https://raw.githubusercontent.com/10ium/clash_rules/refs/heads/main/windows.yaml"\n    interval: 86400\n    path: "./ruleset/windows.yaml"\n  cloudflare:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/cloudflare.yaml"\n    interval: 86400\n    path: "./ruleset/cloudflare.yaml"\n  github:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/github.yaml"\n    interval: 86400\n    path: "./ruleset/xgithub.yaml"\n  google-play:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/google-play.yaml"\n    interval: 86400\n    path: "./ruleset/google-play.yaml"\n  google:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/refs/heads/generated/google.yaml"\n    interval: 86400\n    path: "./ruleset/google.yaml"\n  local_ips:\n    type: http\n    behavior: ipcidr\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/generated/local-ips.yaml"\n    interval: 86400\n    path: "./ruleset/local_ips.yaml"\n  private:\n    type: http\n    behavior: domain\n    url: "https://raw.githubusercontent.com/10ium/V2rayDomains2Clash/generated/private.yaml"\n    interval: 86400\n    path: "./ruleset/private.yaml"';
var GROUPS_TEMPLATE = 'proxy-groups:\n  - name: "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n    type: select\n    proxies:\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u062A\u0648\u0632\u06CC\u0639 \u0628\u0627\u0631 \u0686\u0631\u062E\u0634\u06CC \u2696\uFE0F"\n      - "\u0642\u0637\u0639 \u0627\u06CC\u0646\u062A\u0631\u0646\u062A \u26D4"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://www.svgrepo.com/show/412721/choose.svg"\n\n  - name: "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n    type: select\n    lazy: true\n    proxies:\n__PROXIES_PLACEHOLDER__\n    icon: "https://cdn.jsdelivr.net/npm/lucide-static@1.61.0/icons/hand.svg"\n\n  - name: "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n    type: url-test\n    url: "https://www.gstatic.com/generate_204"\n    interval: 30\n    tolerance: 50\n    lazy: true\n    proxies:\n__PROXIES_PLACEHOLDER__\n    icon: "https://cdn.jsdelivr.net/npm/lucide-static@1.61.0/icons/refresh-cw.svg"\n\n  - name: "\u062A\u0648\u0632\u06CC\u0639 \u0628\u0627\u0631 \u0686\u0631\u062E\u0634\u06CC \u2696\uFE0F"\n    type: load-balance\n    strategy: round-robin\n    url: "https://www.gstatic.com/generate_204"\n    interval: 30\n    lazy: true\n    timeout: 1500\n    proxies:\n__PROXIES_PLACEHOLDER__\n    icon: "https://www.svgrepo.com/show/388466/rotating-forward.svg"\n\n  - name: "\u062F\u0627\u0646\u0644\u0648\u062F \u0645\u0646\u06CC\u062C\u0631 \u{1F4E5}"\n    type: select\n    proxies:\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.sadeemrdp.com/fonts/apps/IDM-Logo.svg"\n\n  - name: "\u062A\u0644\u06AF\u0631\u0627\u0645 \u{1F4AC}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/354443/telegram.svg"\n\n  - name: "\u06CC\u0648\u062A\u06CC\u0648\u0628 \u25B6\uFE0F"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://www.svgrepo.com/show/475700/youtube-color.svg"\n\n  - name: "\u06AF\u0648\u06AF\u0644 \u{1F30D}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/475656/google-color.svg"\n\n  - name: "\u0647\u0648\u0634 \u0645\u0635\u0646\u0648\u0639\u06CC \u{1F916}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/306500/openai.svg"\n\n  - name: "\u062A\u0648\u06CC\u06CC\u062A\u0631 \u{1F426}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/475689/twitter-color.svg"\n\n  - name: "\u0627\u06CC\u0646\u0633\u062A\u0627\u06AF\u0631\u0627\u0645 \u{1F4F8}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://www.svgrepo.com/show/452229/instagram-1.svg"\n\n  - name: "\u06A9\u0644\u0648\u062F\u0641\u0644\u0631 \u2601\uFE0F"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://icon.icepanel.io/Technology/svg/Cloudflare.svg"\n\n  - name: "\u06AF\u06CC\u062A\u0647\u0627\u0628 \u{1F419}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/355033/github.svg"\n\n  - name: "\u0627\u0633\u067E\u0627\u062A\u06CC\u0641\u0627\u06CC \u{1F3B5}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/475684/spotify-color.svg"\n\n  - name: "\u0648\u0627\u062A\u0633 \u0622\u067E \u{1F7E2}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://upload.wikimedia.org/wikipedia/commons/4/4c/WhatsApp_Logo_green.svg"\n\n  - name: "\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u{1F18E}"\n    type: select\n    proxies:\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://www.svgrepo.com/show/336358/ad.svg"\n\n  - name: "\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u0627\u067E \u0647\u0627 \u{1F343}"\n    type: select\n    proxies:\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://www.svgrepo.com/show/12172/smartphone-ad.svg"\n\n  - name: "\u0631\u0647\u06AF\u06CC\u0631\u06CC \u062C\u0647\u0627\u0646\u06CC \u{1F6D1}"\n    type: select\n    proxies:\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://www.svgrepo.com/show/298725/tracking-track.svg"\n\n  - name: "\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n    type: select\n    proxies:\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://commons.wikimedia.org/wiki/Special:Redirect/file/Element_(software)_logo_(2020).svg"\n\n  - name: "\u062A\u06CC\u0645 \u0627\u0633\u067E\u06CC\u06A9 \u{1F3A7}"\n    type: select\n    proxies:\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://cdn.jsdelivr.net/gh/glincker/thesvg@main/public/icons/teamspeak/default.svg"\n\n  - name: "\u062F\u0644\u062A\u0627\u0686\u062A \u2709\uFE0F"\n    type: select\n    proxies:\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://commons.wikimedia.org/wiki/Special:Redirect/file/Delta_chat_(Instant_Messenger)_logo.svg"\n\n  - name: "\u0633\u0627\u06CC\u062A\u0627\u06CC \u0645\u062E\u0631\u0628 \u26A0\uFE0F"\n    type: select\n    proxies:\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://www.svgrepo.com/show/381135/cyber-crime-cyber-phishing-fraud-hack-money.svg"\n\n  - name: "\u0627\u0633\u062A\u06CC\u0645 \u{1F5A5}\uFE0F"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/452107/steam.svg"\n\n  - name: "\u06AF\u06CC\u0645 \u{1F3AE}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/167729/game-controller.svg"\n\n  - name: "\u062A\u0648\u06CC\u06CC\u0686 \u{1F4E1}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://cdn.jsdelivr.net/gh/simple-icons/simple-icons@develop/icons/twitch.svg"\n\n  - name: "\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n    type: select\n    proxies:\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://upload.wikimedia.org/wikipedia/commons/3/36/Flag_of_Iran_%28civil%29.svg"\n\n  - name: "\u0648\u06CC\u0646\u062F\u0648\u0632 \u{1F9CA}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n    icon: "https://icon.icepanel.io/Technology/svg/Windows-11.svg"\n\n  - name: "\u062F\u06CC\u0633\u06A9\u0648\u0631\u062F \u{1F5E3}\uFE0F"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6/svgs/brands/discord.svg"\n\n  - name: "\u0627\u0633\u062A\u0631\u06CC\u0645\u06CC\u0648 \u{1F3AC}"\n    type: select\n    proxies:\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://stremio.github.io/stremio-addon-guide/img/stremio.svg"\n\n  - name: "\u0627\u0646\u06CC \u062F\u0633\u06A9 \u{1F534}"\n    type: select\n    proxies:\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    icon: "https://www.svgrepo.com/show/331289/anydesk.svg"\n\n  - name: "\u0633\u0627\u06CC\u062A\u0627\u06CC \u0633\u0627\u0646\u0633\u0648\u0631\u06CC \u{1F92C}"\n    type: select\n    proxies:\n      - "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n      - "\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n      - "\u062E\u0648\u062F\u06A9\u0627\u0631 (\u0628\u0647\u062A\u0631\u06CC\u0646 \u067E\u06CC\u0646\u06AF) \u{1F916}"\n      - "\u062F\u0633\u062A\u06CC \u{1F90F}\u{1F3FB}"\n      - "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    icon: "https://cdn.jsdelivr.net/npm/lucide-static@1.61.0/icons/clapperboard.svg"\n\n  - name: "\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n    type: select\n    proxies:\n      - "DIRECT"\n    hidden: true\n    icon: "https://www.svgrepo.com/show/6318/connection.svg"\n\n  - name: "\u0642\u0637\u0639 \u0627\u06CC\u0646\u062A\u0631\u0646\u062A \u26D4"\n    type: select\n    proxies:\n      - "REJECT"\n    hidden: true\n    icon: "https://www.svgrepo.com/show/305372/wifi-off.svg"\n\n  - name: "\u0627\u062C\u0627\u0632\u0647 \u0646\u062F\u0627\u062F\u0646 \u{1F6AB}"\n    type: select\n    proxies:\n      - "REJECT"\n    hidden: true\n    icon: "https://www.svgrepo.com/show/444307/gui-ban.svg"\n';
var RULES_BLOCK = 'rules:\n  - "IP-CIDR,127.0.0.0/8,\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F,no-resolve"\n  - "DOMAIN,localhost,\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n  - "RULE-SET,local_ips,\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n  - "RULE-SET,private,\u0628\u062F\u0648\u0646 \u0641\u06CC\u0644\u062A\u0631\u0634\u06A9\u0646 \u{1F6E1}\uFE0F"\n  - "RULE-SET,DownloadManagers,\u062F\u0627\u0646\u0644\u0648\u062F \u0645\u0646\u06CC\u062C\u0631 \u{1F4E5}"\n  - "RULE-SET,Download,\u062F\u0627\u0646\u0644\u0648\u062F \u0645\u0646\u06CC\u062C\u0631 \u{1F4E5}"\n  - "RULE-SET,stremio,\u0627\u0633\u062A\u0631\u06CC\u0645\u06CC\u0648 \u{1F3AC}"\n  - "PROCESS-NAME,im.vector.app,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "PROCESS-NAME,io.element.android.x,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "PROCESS-NAME,Element.exe,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "DOMAIN-SUFFIX,aklispro.sbs,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "DOMAIN-SUFFIX,chat.aklispro.sbs,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "DOMAIN-SUFFIX,site.aklispro.sbs,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "DOMAIN-SUFFIX,electonet.xyz,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "DOMAIN-SUFFIX,chat.electonet.xyz,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "DOMAIN-SUFFIX,rainbuwu.ir,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "DOMAIN-SUFFIX,cinny.rainbuwu.ir,\u0627\u0644\u0645\u0646\u062A \u{1F4AC}"\n  - "PROCESS-NAME,chat.delta,\u062F\u0644\u062A\u0627\u0686\u062A \u2709\uFE0F"\n  - "PROCESS-NAME,DeltaChat.exe,\u062F\u0644\u062A\u0627\u0686\u062A \u2709\uFE0F"\n  - "DOMAIN-SUFFIX,arsalandalvand.ir,\u062F\u0644\u062A\u0627\u0686\u062A \u2709\uFE0F"\n  - "DST-PORT,993,\u062F\u0644\u062A\u0627\u0686\u062A \u2709\uFE0F"\n  - "DST-PORT,465,\u062F\u0644\u062A\u0627\u0686\u062A \u2709\uFE0F"\n  - "DST-PORT,587,\u062F\u0644\u062A\u0627\u0686\u062A \u2709\uFE0F"\n  - "PROCESS-NAME,com.teamspeak.ts3client,\u062A\u06CC\u0645 \u0627\u0633\u067E\u06CC\u06A9 \u{1F3A7}"\n  - "PROCESS-NAME,ts3client_win64.exe,\u062A\u06CC\u0645 \u0627\u0633\u067E\u06CC\u06A9 \u{1F3A7}"\n  - "PROCESS-NAME,ts3client_win32.exe,\u062A\u06CC\u0645 \u0627\u0633\u067E\u06CC\u06A9 \u{1F3A7}"\n  - "PROCESS-NAME,TeamSpeak.exe,\u062A\u06CC\u0645 \u0627\u0633\u067E\u06CC\u06A9 \u{1F3A7}"\n  - "DOMAIN-SUFFIX,ag.tssq.ir,\u062A\u06CC\u0645 \u0627\u0633\u067E\u06CC\u06A9 \u{1F3A7}"\n  - "DST-PORT,9987,\u062A\u06CC\u0645 \u0627\u0633\u067E\u06CC\u06A9 \u{1F3A7}"\n  - "RULE-SET,BanProgramAD,\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u0627\u067E \u0647\u0627 \u{1F343}"\n  - "RULE-SET,BanAD,\u0631\u0647\u06AF\u06CC\u0631\u06CC \u062C\u0647\u0627\u0646\u06CC \u{1F6D1}"\n  - "RULE-SET,PrivateTracker,\u0631\u0647\u06AF\u06CC\u0631\u06CC \u062C\u0647\u0627\u0646\u06CC \u{1F6D1}"\n  - "RULE-SET,category_public_tracker,\u0631\u0647\u06AF\u06CC\u0631\u06CC \u062C\u0647\u0627\u0646\u06CC \u{1F6D1}"\n  - "RULE-SET,malware,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0645\u062E\u0631\u0628 \u26A0\uFE0F"\n  - "RULE-SET,phishing,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0645\u062E\u0631\u0628 \u26A0\uFE0F"\n  - "RULE-SET,cryptominers,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0645\u062E\u0631\u0628 \u26A0\uFE0F"\n  - "RULE-SET,warninglist,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0645\u062E\u0631\u0628 \u26A0\uFE0F"\n  - "RULE-SET,Ponzi,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0645\u062E\u0631\u0628 \u26A0\uFE0F"\n  - "RULE-SET,LiteAds,\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u{1F18E}"\n  - "RULE-SET,iran_ads,\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u{1F18E}"\n  - "RULE-SET,PersianBlocker,\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u{1F18E}"\n  - "RULE-SET,ads,\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u{1F18E}"\n  - "RULE-SET,BanEasyList,\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u{1F18E}"\n  - "RULE-SET,twitch,\u062A\u0648\u06CC\u06CC\u0686 \u{1F4E1}"\n  - "PROCESS-NAME,Telegram.exe,\u062A\u0644\u06AF\u0631\u0627\u0645 \u{1F4AC}"\n  - "PROCESS-NAME,org.telegram.messenger,\u062A\u0644\u06AF\u0631\u0627\u0645 \u{1F4AC}"\n  - "PROCESS-NAME,org.telegram.messenger.web,\u062A\u0644\u06AF\u0631\u0627\u0645 \u{1F4AC}"\n  - "RULE-SET,telegram,\u062A\u0644\u06AF\u0631\u0627\u0645 \u{1F4AC}"\n  - "RULE-SET,YouTube,\u06CC\u0648\u062A\u06CC\u0648\u0628 \u25B6\uFE0F"\n  - "RULE-SET,youtube,\u06CC\u0648\u062A\u06CC\u0648\u0628 \u25B6\uFE0F"\n  - "RULE-SET,YouTubeMusic,\u06CC\u0648\u062A\u06CC\u0648\u0628 \u25B6\uFE0F"\n  - "PROCESS-NAME,com.anydesk.anydeskandroid,\u0627\u0646\u06CC \u062F\u0633\u06A9 \u{1F534}"\n  - "PROCESS-NAME,AnyDesk.exe,\u0627\u0646\u06CC \u062F\u0633\u06A9 \u{1F534}"\n  - "DOMAIN-SUFFIX,anydesk.com,\u0627\u0646\u06CC \u062F\u0633\u06A9 \u{1F534}"\n  - "PROCESS-NAME,rustdesk.exe,\u0627\u0646\u06CC \u062F\u0633\u06A9 \u{1F534}"\n  - "PROCESS-NAME,com.carriez.flutter_hbb,\u0627\u0646\u06CC \u062F\u0633\u06A9 \u{1F534}"\n  - "PROCESS-NAME,dorsandesk.exe,\u0627\u0646\u06CC \u062F\u0633\u06A9 \u{1F534}"\n  - "PROCESS-NAME,Twitter.exe,\u062A\u0648\u06CC\u06CC\u062A\u0631 \u{1F426}"\n  - "PROCESS-NAME,com.twitter.android,\u062A\u0648\u06CC\u06CC\u062A\u0631 \u{1F426}"\n  - "RULE-SET,Chotwitter,\u062A\u0648\u06CC\u06CC\u062A\u0631 \u{1F426}"\n  - "RULE-SET,mihTwitter,\u062A\u0648\u06CC\u06CC\u062A\u0631 \u{1F426}"\n  - "RULE-SET,Domtwitter,\u062A\u0648\u06CC\u06CC\u062A\u0631 \u{1F426}"\n  - "PROCESS-NAME,com.spotify.music,\u0627\u0633\u067E\u0627\u062A\u06CC\u0641\u0627\u06CC \u{1F3B5}"\n  - "PROCESS-NAME,Spotify.exe,\u0627\u0633\u067E\u0627\u062A\u06CC\u0641\u0627\u06CC \u{1F3B5}"\n  - "RULE-SET,DomainSpotify,\u0627\u0633\u067E\u0627\u062A\u06CC\u0641\u0627\u06CC \u{1F3B5}"\n  - "RULE-SET,mihspotify,\u0627\u0633\u067E\u0627\u062A\u06CC\u0641\u0627\u06CC \u{1F3B5}"\n  - "PROCESS-NAME,com.instagram.android,\u0627\u06CC\u0646\u0633\u062A\u0627\u06AF\u0631\u0627\u0645 \u{1F4F8}"\n  - "RULE-SET,instagram,\u0627\u06CC\u0646\u0633\u062A\u0627\u06AF\u0631\u0627\u0645 \u{1F4F8}"\n  - "RULE-SET,censor,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0633\u0627\u0646\u0633\u0648\u0631\u06CC \u{1F92C}"\n  - "RULE-SET,apps,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,iran,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,arvancloud,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,derakcloud,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,iranserver,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,parspack,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,irasn,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,ircidr,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,ir,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,category_ir,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "DOMAIN-SUFFIX,unimics.com,\u0633\u0627\u06CC\u062A\u0627\u06CC \u0627\u06CC\u0631\u0627\u0646\u06CC \u{1F1EE}\u{1F1F7}"\n  - "RULE-SET,whatsapp,\u0648\u0627\u062A\u0633 \u0622\u067E \u{1F7E2}"\n  - "RULE-SET,Ai,\u0647\u0648\u0634 \u0645\u0635\u0646\u0648\u0639\u06CC \u{1F916}"\n  - "RULE-SET,category-ai,\u0647\u0648\u0634 \u0645\u0635\u0646\u0648\u0639\u06CC \u{1F916}"\n  - "RULE-SET,google-play,\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n  - "RULE-SET,google,\u06AF\u0648\u06AF\u0644 \u{1F30D}"\n  - "RULE-SET,steam,\u0627\u0633\u062A\u06CC\u0645 \u{1F5A5}\uFE0F"\n  - "RULE-SET,SteamRegionCheck,\u0627\u0633\u062A\u06CC\u0645 \u{1F5A5}\uFE0F"\n  - "RULE-SET,game,\u06AF\u06CC\u0645 \u{1F3AE}"\n  - "RULE-SET,GameDownload,\u06AF\u06CC\u0645 \u{1F3AE}"\n  - "RULE-SET,category-games,\u06AF\u06CC\u0645 \u{1F3AE}"\n  - "RULE-SET,Xbox,\u06AF\u06CC\u0645 \u{1F3AE}"\n  - "RULE-SET,discord,\u062F\u06CC\u0633\u06A9\u0648\u0631\u062F \u{1F5E3}\uFE0F"\n  - "RULE-SET,xiaomi_white_list,\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n  - "RULE-SET,xiaomi_block_list,\u062A\u0628\u0644\u06CC\u063A\u0627\u062A \u0627\u067E \u0647\u0627 \u{1F343}"\n  - "RULE-SET,windows,\u0648\u06CC\u0646\u062F\u0648\u0632 \u{1F9CA}"\n  - "RULE-SET,cloudflare,\u06A9\u0644\u0648\u062F\u0641\u0644\u0631 \u2601\uFE0F"\n  - "RULE-SET,github,\u06AF\u06CC\u062A\u0647\u0627\u0628 \u{1F419}"\n  - "PROCESS-NAME,com.android.vending,\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n  - "PROCESS-NAME,com.google.android.gms,\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n  - "IP-CIDR,10.10.34.0/24,\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"\n  - "MATCH,\u0646\u0648\u0639 \u0627\u0646\u062A\u062E\u0627\u0628 \u067E\u0631\u0648\u06A9\u0633\u06CC \u{1F500}"';
function buildMihomoConfig(rawProfiles, options = {}) {
  const inputList = Array.isArray(rawProfiles) ? rawProfiles : [rawProfiles];
  const profiles = options.skipFilter ? inputList : filterAndDeduplicateProxies(inputList, options);
  const proxiesYaml = [];
  const proxyNames = [];
  const usedNames = /* @__PURE__ */ new Set();
  for (let i2 = 0; i2 < profiles.length; i2++) {
    const p = profiles[i2];
    let baseName = removeControlChars(p.name || `Proxy-${i2 + 1}`).trim() || `Proxy-${i2 + 1}`;
    let uniqueName = baseName;
    let count = 1;
    while (usedNames.has(uniqueName)) {
      uniqueName = `${baseName} #${count++}`;
    }
    usedNames.add(uniqueName);
    const pCopy = { ...p, name: uniqueName };
    const formatted = formatProxyYaml(pCopy);
    if (formatted) {
      proxiesYaml.push(formatted);
      proxyNames.push(JSON.stringify(uniqueName));
    }
  }
  const proxyNamesListYaml = proxyNames.length > 0 ? proxyNames.map((n) => `      - ${n}`).join("\n") : '      - "DIRECT"';
  const proxiesSection = proxiesYaml.length > 0 ? proxiesYaml.join("\n\n") : '  - name: "DIRECT"\n    type: direct';
  const renderedGroups = GROUPS_TEMPLATE.replaceAll("__PROXIES_PLACEHOLDER__", proxyNamesListYaml);
  const fullYaml = `${HEADER_BLOCK}

proxies:
${proxiesSection}

${renderedGroups}

${RULES_BLOCK}
`;
  return fullYaml.replace(/[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]/g, "");
}

// src/parsers/xray.js
function base64Url(text) {
  return Buffer.from(text, "utf8").toString("base64").replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/g, "");
}
function utf8ToBase64(text) {
  return Buffer.from(text, "utf8").toString("base64");
}
function hostForUri(host) {
  const value = String(host || "");
  return value.includes(":") && !value.startsWith("[") ? `[${value}]` : value;
}
function encodeHash(text) {
  return encodeURIComponent(text || "Config");
}
function streamQuery(stream = {}) {
  const q = new URLSearchParams();
  const network = stream.network || "tcp";
  const security = stream.security || "none";
  q.set("security", security);
  q.set("type", network);
  if (network === "ws") {
    const ws = stream.wsSettings || {};
    if (ws.host || ws.headers && ws.headers.Host) q.set("host", ws.host || ws.headers.Host);
    if (ws.path) q.set("path", ws.path);
  } else if (network === "grpc") {
    const grpc = stream.grpcSettings || {};
    if (grpc.serviceName) q.set("serviceName", grpc.serviceName);
    if (grpc.authority) q.set("authority", grpc.authority);
    if (grpc.multiMode) q.set("mode", "multi");
  } else if (network === "http" || network === "h2") {
    const h2 = stream.httpSettings || stream.httpupgradeSettings || {};
    if (Array.isArray(h2.host) && h2.host[0]) q.set("host", h2.host[0]);
    else if (typeof h2.host === "string" && h2.host) q.set("host", h2.host);
    if (h2.path) q.set("path", h2.path);
  } else if (network === "httpupgrade") {
    const hu = stream.httpupgradeSettings || stream.httpSettings || {};
    if (hu.host) q.set("host", hu.host);
    if (hu.path) q.set("path", hu.path);
  } else if (network === "xhttp" || network === "splithttp") {
    const xhttp = stream.xhttpSettings || stream.splithttpSettings || {};
    if (xhttp.host) q.set("host", xhttp.host);
    if (xhttp.path) q.set("path", xhttp.path);
    if (xhttp.mode) q.set("mode", xhttp.mode);
    const xPad = xhttp.xPaddingBytes || xhttp.x_padding_bytes || xhttp.extra?.xPaddingBytes || xhttp.extra?.x_padding_bytes;
    if (xPad) q.set("x_padding_bytes", String(xPad));
    if (xhttp.extra) q.set("extra", typeof xhttp.extra === "string" ? xhttp.extra : JSON.stringify(xhttp.extra));
  } else if (network === "xdrive") {
    const xd = stream.xdriveSettings || {};
    if (xd.service) q.set("service", xd.service);
    if (xd.backend) q.set("backend", xd.backend);
    if (xd.endpoint) q.set("endpoint", xd.endpoint);
    if (xd.concurrency) q.set("concurrency", String(Math.min(128, parseInt(xd.concurrency, 10) || 8)));
  } else if (network === "tcp") {
    const tcp = stream.tcpSettings || {};
    if (tcp.header?.type && tcp.header.type !== "none") q.set("headerType", tcp.header.type);
  } else if (network === "kcp") {
    const kcp = stream.kcpSettings || {};
    if (kcp.header?.type && kcp.header.type !== "none") q.set("headerType", kcp.header.type);
    if (kcp.seed) q.set("seed", kcp.seed);
  }
  if (security === "tls") {
    const tls = stream.tlsSettings || {};
    if (tls.serverName) q.set("sni", tls.serverName);
    q.set("fp", tls.fingerprint || "chrome");
    if (Array.isArray(tls.alpn) && tls.alpn.length) q.set("alpn", tls.alpn.join(","));
    if (tls.allowInsecure) q.set("allowInsecure", "1");
  } else if (security === "reality") {
    const reality = stream.realitySettings || {};
    if (reality.serverName) q.set("sni", reality.serverName);
    q.set("fp", reality.fingerprint || "chrome");
    if (reality.publicKey) q.set("pbk", reality.publicKey);
    if (reality.shortId) q.set("sid", reality.shortId);
    if (reality.spiderX) q.set("spx", reality.spiderX);
    if (reality.supportX25519mlkem768) q.set("support-x25519mlkem768", "true");
  }
  if (stream.finalmaskSettings || stream.finalmask) {
    const fm = stream.finalmaskSettings || stream.finalmask;
    if (fm.type) {
      const fmType = String(fm.type).toLowerCase() === "sudoku" ? "tsudoku" : String(fm.type);
      q.set("finalmaskType", fmType);
    }
    const pads = fm.paddings || fm.padding;
    if (pads) {
      const pArr = Array.isArray(pads) ? pads : [pads];
      if (pArr[0]) {
        if (pArr[0].direction) q.set("fmDir", pArr[0].direction);
        if (pArr[0].length) q.set("fmLen", String(pArr[0].length));
        if (pArr[0].delay) q.set("fmDelay", String(pArr[0].delay));
        if (pArr[0].frame) q.set("fmFrame", String(pArr[0].frame));
      }
    }
  }
  return q;
}
function vlessLink(outbound, name) {
  const vnext = outbound.settings?.vnext?.[0];
  const user = vnext?.users?.[0];
  if (!vnext || !user?.id) return null;
  const q = streamQuery(outbound.streamSettings || {});
  q.set("encryption", user.encryption || "none");
  const net = outbound.streamSettings?.network || "tcp";
  if (net === "tcp" && user.flow) q.set("flow", user.flow);
  return `vless://${encodeURIComponent(user.id)}@${hostForUri(vnext.address)}:${vnext.port}?${q.toString()}#${encodeHash(name)}`;
}
function trojanLink(outbound, name) {
  const server = outbound.settings?.servers?.[0];
  if (!server?.address || !server?.port || !server?.password) return null;
  const q = streamQuery(outbound.streamSettings || {});
  return `trojan://${encodeURIComponent(server.password)}@${hostForUri(server.address)}:${server.port}?${q.toString()}#${encodeHash(name)}`;
}
function vmessLink(outbound, name) {
  const vnext = outbound.settings?.vnext?.[0];
  const user = vnext?.users?.[0];
  if (!vnext || !user?.id) return null;
  const s = outbound.streamSettings || {};
  const network = s.network || "tcp";
  const tls = s.tlsSettings || {};
  const ws = s.wsSettings || {};
  const grpc = s.grpcSettings || {};
  const xhttp = s.xhttpSettings || s.splithttpSettings || {};
  const legacy = {
    v: "2",
    ps: name || "VMess Config",
    add: String(vnext.address || ""),
    port: String(vnext.port || ""),
    id: String(user.id || ""),
    aid: String(user.alterId ?? 0),
    scy: String(user.security || "auto"),
    net: network,
    type: "none",
    host: network === "ws" ? ws.host || ws.headers && ws.headers.Host || "" : network === "grpc" ? grpc.authority || "" : (network === "xhttp" || network === "splithttp") ? xhttp.host || "" : "",
    path: network === "ws" ? ws.path || "" : network === "grpc" ? grpc.serviceName || "" : (network === "xhttp" || network === "splithttp") ? xhttp.path || "" : "",
    tls: s.security === "tls" ? "tls" : "",
    sni: tls.serverName || "",
    alpn: Array.isArray(tls.alpn) ? tls.alpn.join(",") : "",
    fp: tls.fingerprint || ""
  };
  if (network === "xhttp" || network === "splithttp") {
    if (xhttp.mode) legacy.mode = xhttp.mode;
    const xPad = xhttp.xPaddingBytes || xhttp.x_padding_bytes || xhttp.extra?.xPaddingBytes;
    if (xPad) legacy.x_padding_bytes = String(xPad);
    if (xhttp.extra) legacy.extra = xhttp.extra;
  }
  return "vmess://" + utf8ToBase64(JSON.stringify(legacy));
}
function shadowsocksLink(outbound, name) {
  const server = outbound.settings?.servers?.[0];
  if (!server?.address || !server?.port || !server?.method || server.password == null) return null;
  const auth = base64Url(`${server.method}:${server.password}`);
  return `ss://${auth}@${hostForUri(server.address)}:${server.port}#${encodeHash(name)}`;
}
function socksLink(outbound, name) {
  const server = outbound.settings?.servers?.[0];
  if (!server?.address || !server?.port) return null;
  const user = server.users?.[0];
  let auth = "";
  if (user?.user && user?.pass) {
    auth = `${encodeURIComponent(user.user)}:${encodeURIComponent(user.pass)}@`;
  }
  return `socks5://${auth}${hostForUri(server.address)}:${server.port}#${encodeHash(name)}`;
}
function httpProxyLink(outbound, name) {
  const server = outbound.settings?.servers?.[0];
  if (!server?.address || !server?.port) return null;
  const user = server.users?.[0];
  let auth = "";
  if (user?.user && user?.pass) {
    auth = `${encodeURIComponent(user.user)}:${encodeURIComponent(user.pass)}@`;
  }
  return `http://${auth}${hostForUri(server.address)}:${server.port}#${encodeHash(name)}`;
}
function wireguardLink(outbound, name) {
  const s = outbound.settings || {};
  if (!s.secretKey) return null;
  const peer = s.peers?.[0] || {};
  const endpoint = peer.endpoint || `${s.address || "127.0.0.1"}:${s.port || 51820}`;
  const address = Array.isArray(s.address) ? s.address.join(",") : s.address || "";
  const q = new URLSearchParams();
  if (peer.publicKey) q.set("publickey", peer.publicKey);
  if (address) q.set("address", address);
  if (peer.presharedKey) q.set("presharedkey", peer.presharedKey);
  if (s.mtu) q.set("mtu", String(s.mtu));
  const rawRes = s.reserved || outbound.rawProfile?.reserved;
  if (rawRes) {
    const resStr = Array.isArray(rawRes) ? rawRes.join(",") : String(rawRes);
    q.set("reserved", resStr);
  }
  const ka = s.keepalive || outbound.rawProfile?.keepalive || outbound.rawProfile?.persistentKeepalive;
  if (ka) {
    q.set("keepalive", String(ka));
  }
  const awg = s.amneziaOptions || outbound.rawProfile?.amneziaOptions || outbound.amnezia;
  if (awg) {
    if (awg.wnoise) q.set("wnoise", awg.wnoise);
    if (awg.wnoisecount !== void 0) q.set("wnoisecount", String(awg.wnoisecount));
    else if (awg.jc !== void 0) q.set("wnoisecount", String(awg.jc));
    if (awg.wpayloadsize) q.set("wpayloadsize", awg.wpayloadsize);
    else if (awg.jmin !== void 0 && awg.jmax !== void 0) q.set("wpayloadsize", `${awg.jmin}-${awg.jmax}`);
    if (awg.wnoisedelay) q.set("wnoisedelay", awg.wnoisedelay);
    if (awg.jc !== void 0) q.set("jc", String(awg.jc));
    if (awg.jmin !== void 0) q.set("jmin", String(awg.jmin));
    if (awg.jmax !== void 0) q.set("jmax", String(awg.jmax));
    if (awg.s1 !== void 0) q.set("s1", String(awg.s1));
    if (awg.s2 !== void 0) q.set("s2", String(awg.s2));
    if (awg.h1 !== void 0) q.set("h1", String(awg.h1));
    if (awg.h2 !== void 0) q.set("h2", String(awg.h2));
    if (awg.h3 !== void 0) q.set("h3", String(awg.h3));
    if (awg.h4 !== void 0) q.set("h4", String(awg.h4));
  }
  return `wireguard://${encodeURIComponent(s.secretKey)}@${endpoint}?${q.toString()}#${encodeHash(name)}`;
}
function hysteria2Link(p, name) {
  const q = new URLSearchParams();
  if (p.sni) q.set("sni", p.sni);
  if (p.insecure || p.skipCertVerify) q.set("insecure", "1");
  if (p.obfs) q.set("obfs", p.obfs);
  if (p.obfsPassword) q.set("obfs-password", p.obfsPassword);
  return `hysteria2://${encodeURIComponent(p.password || "")}@${hostForUri(p.server)}:${p.serverPort || 443}?${q.toString()}#${encodeHash(name)}`;
}
function hysteriaLink(p, name) {
  const q = new URLSearchParams();
  if (p.auth_str || p.auth) q.set("auth", p.auth_str || p.auth);
  if (p.sni) q.set("peer", p.sni);
  if (p.protocolParam) q.set("protocol", p.protocolParam);
  if (p.insecure) q.set("insecure", "1");
  if (p.up) q.set("upmbps", String(p.up));
  if (p.down) q.set("downmbps", String(p.down));
  return `hysteria://${hostForUri(p.server)}:${p.serverPort || 443}?${q.toString()}#${encodeHash(name)}`;
}
function tuicLink(p, name) {
  const q = new URLSearchParams();
  if (p.congestion_control) q.set("congestion_control", p.congestion_control);
  if (p.udp_relay_mode) q.set("udp_relay_mode", p.udp_relay_mode);
  if (p.sni) q.set("sni", p.sni);
  return `tuic://${encodeURIComponent(p.uuid || "")}:${encodeURIComponent(p.password || "")}@${hostForUri(p.server)}:${p.serverPort || 443}?${q.toString()}#${encodeHash(name)}`;
}
function anytlsLink(p, name) {
  const q = new URLSearchParams();
  if (p.sni) q.set("sni", p.sni);
  if (p.insecure || p.skipCertVerify) q.set("insecure", "1");
  if (p.fingerprint) q.set("fp", p.fingerprint);
  if (p.alpn) q.set("alpn", Array.isArray(p.alpn) ? p.alpn.join(",") : p.alpn);
  return `anytls://${encodeURIComponent(p.password || "")}@${hostForUri(p.server)}:${p.serverPort || 443}?${q.toString()}#${encodeHash(name)}`;
}
function naiveLink(p, name) {
  const q = new URLSearchParams();
  if (p.sni) q.set("sni", p.sni);
  if (p.insecure || p.skipCertVerify) q.set("insecure", "1");
  const auth = p.username ? `${encodeURIComponent(p.username)}:${encodeURIComponent(p.password || "")}` : encodeURIComponent(p.password || "");
  return `naive+https://${auth}@${hostForUri(p.server)}:${p.serverPort || 443}?${q.toString()}#${encodeHash(name)}`;
}
function masqueLink(p, name) {
  const q = new URLSearchParams();
  if (p.network || p.transport) q.set("transport", p.network || p.transport);
  const addr = p.localAddress || p.address || p.ip || "172.16.0.2/32";
  if (addr) q.set("address", addr);
  if (p.mtu) q.set("mtu", String(p.mtu));
  if (p.remoteDNS || p.remoteDns) q.set("remoteDNS", p.remoteDNS || p.remoteDns);
  else if (p.dns) {
    const dStr = Array.isArray(p.dns) ? p.dns.join(",") : String(p.dns);
    q.set("remoteDNS", dStr);
  }
  if (p.sni) q.set("sni", p.sni);
  if (p.insecure || p.skipCertVerify) q.set("insecure", "1");
  const ka = p.keepalive || p.persistentKeepalive;
  if (ka) q.set("keepalive", String(ka));
  if (p.publicKey || p["public-key"]) q.set("publickey", p.publicKey || p["public-key"]);
  const awg = p.amneziaOptions || p.amneziaConfig || p.awg || {};
  if (p.wnoise || awg.wnoise) q.set("wnoise", p.wnoise || awg.wnoise);
  if (p.wnoisecount || awg.wnoisecount || awg.jc) q.set("wnoisecount", String(p.wnoisecount || awg.wnoisecount || awg.jc));
  if (p.wnoisedelay || awg.wnoisedelay) q.set("wnoisedelay", String(p.wnoisedelay || awg.wnoisedelay));
  if (p.wpayloadsize || awg.wpayloadsize) q.set("wpayloadsize", String(p.wpayloadsize || awg.wpayloadsize));
  else if (awg.jmin !== void 0 && awg.jmax !== void 0) q.set("wpayloadsize", `${awg.jmin}-${awg.jmax}`);
  const auth = p.privateKey || p["private-key"] || p.password || p.uuid || "";
  return `masque://${encodeURIComponent(auth)}@${hostForUri(p.server)}:${p.serverPort || 443}?${q.toString()}#${encodeHash(name)}`;
}
function buildStreamSettings(vp) {
  if (!vp || typeof vp !== "object") return {};
  let network = String(vp.network || vp.transport || vp.net || "tcp").toLowerCase();
  const realityOpts = vp['reality-opts'] || vp.realityOpts || {};
  const wsOpts = vp['ws-opts'] || vp.wsOpts || {};
  const grpcOpts = vp['grpc-opts'] || vp.grpcOpts || {};
  const h2Opts = vp['h2-opts'] || vp.h2Opts || {};
  if (network === "websocket") network = "ws";
  if (network === "splithttp") network = "xhttp";
  const xhttpOpts = vp['xhttp-opts'] || vp.xhttpOpts || {};
  const rawSec = String(vp.security || "").toLowerCase();
  const protoLow = String(vp.protocol || vp.type || "").toLowerCase();
  const isCipherToken = ["auto", "aes-128-gcm", "chacha20-poly1305", "zero"].includes(rawSec) || (protoLow === "vmess" && rawSec === "none");
  const resolvedSecurity = (vp.reality || rawSec === "reality")
    ? "reality"
    : ((!isCipherToken && rawSec === "tls") || vp.tls === true || vp.tls === "tls")
      ? "tls"
      : "none";
  const stream = {
    network,
    security: resolvedSecurity
  };
  if (stream.network === "ws") {
    stream.wsSettings = {
      path: vp.path || vp.wsPath || wsOpts.path || "/",
      headers: { Host: vp.host || vp.sni || "" }
    };
  } else if (stream.network === "grpc") {
    stream.grpcSettings = {
      serviceName: vp.serviceName || vp.grpcServiceName || grpcOpts['grpc-service-name'] || "",
      authority: vp.authority || ""
    };
  } else if (stream.network === "xhttp") {
    stream.xhttpSettings = {
      path: vp.path || vp.xhttpPath || xhttpOpts.path || "/",
      host: vp.host || xhttpOpts.host || "",
      mode: vp.mode || xhttpOpts.mode || "auto"
    };
    const xPad = vp.xPaddingBytes || vp["x-padding-bytes"] || vp.x_padding_bytes || xhttpOpts["x-padding-bytes"] || vp.extra?.xPaddingBytes;
    if (xPad) stream.xhttpSettings.xPaddingBytes = String(xPad);
    if (vp.extra) stream.xhttpSettings.extra = vp.extra;
  }
  if (stream.security === "tls") {
    stream.tlsSettings = {
      serverName: vp.sni || vp.serverName || vp.servername || vp.host || "",
      fingerprint: vp.fingerprint || vp.fp || "chrome",
      allowInsecure: Boolean(vp.insecure || vp.allowInsecure)
    };
    const alpnArr = Array.isArray(vp.alpn)
      ? vp.alpn
      : (vp.alpn ? String(vp.alpn).split(",").map((s) => s.trim()).filter(Boolean) : []);
    if (alpnArr.length) stream.tlsSettings.alpn = alpnArr;
  } else if (stream.security === "reality") {
    stream.realitySettings = {
      serverName: vp.sni || vp.serverName || vp.servername || vp.host || "",
      fingerprint: vp.fingerprint || vp.fp || "chrome",
      publicKey: vp.publicKey || vp.pbk || realityOpts['public-key'] || "",
      shortId: vp.shortId || vp.sid || realityOpts['short-id'] || "",
      spiderX: vp.spiderX || vp.spx || realityOpts['spider-x'] || ""
    };
    if (vp.supportX25519mlkem768 || vp["support-x25519mlkem768"] || realityOpts["support-x25519mlkem768"]) {
      stream.realitySettings.supportX25519mlkem768 = true;
    }
  }
  return stream;
}
function convertProfileToXrayOutbound(profile) {
  const vp = profile.v2rayProfile || profile;
  const remarks = profile.name || profile.remarks || vp.remarks || "Decrypted Profile";
  const server = vp.server || profile.server || profile.address?.split(":")[0] || "127.0.0.1";
  const port = parseInt(vp.serverPort || vp.port || profile.serverPort || profile.port || profile.address?.split(":")[1] || "443", 10);
  const configType = Number(vp.configType);
  const protocolStr = String(vp.type || vp.protocol || profile.type || profile.protocol || "").toLowerCase();
  let protocol = "vless";
  if (configType === 3 || protocolStr === "shadowsocks" || protocolStr === "ss") {
    protocol = "shadowsocks";
  } else if (configType === 2 || protocolStr === "vmess") {
    protocol = "vmess";
  } else if (configType === 4 || protocolStr === "trojan") {
    protocol = "trojan";
  } else if (configType === 5 || protocolStr === "vless") {
    protocol = "vless";
  } else if (protocolStr === "socks" || protocolStr === "socks5") {
    protocol = "socks";
  } else if (protocolStr === "http") {
    protocol = "http";
  } else if (protocolStr === "wireguard" || protocolStr === "wg") {
    protocol = "wireguard";
  } else if (protocolStr === "hysteria2" || protocolStr === "hy2") {
    protocol = "hysteria2";
  } else if (protocolStr === "hysteria") {
    protocol = "hysteria";
  } else if (protocolStr === "tuic") {
    protocol = "tuic";
  } else if (protocolStr === "anytls") {
    protocol = "anytls";
  }
  const streamSettings = profile.streamSettings || buildStreamSettings(vp);
  let settings = {};
  if (protocol === "vless") {
    const net = streamSettings.network || "tcp";
    settings = {
      vnext: [{
        address: server,
        port,
        users: [{
          id: vp.uuid || vp.password || "",
          encryption: "none",
          ...net === "tcp" && vp.flow ? { flow: vp.flow } : {}
        }]
      }]
    };
  } else if (protocol === "vmess") {
    settings = {
      vnext: [{
        address: server,
        port,
        users: [{
          id: vp.uuid || vp.password || "",
          alterId: parseInt(vp.alterId ?? 0, 10),
          security: vp.security || "auto"
        }]
      }]
    };
  } else if (protocol === "trojan") {
    settings = {
      servers: [{
        address: server,
        port,
        password: vp.password || ""
      }]
    };
  } else if (protocol === "shadowsocks") {
    settings = {
      servers: [{
        address: server,
        port,
        method: vp.method || vp.cipher || "aes-128-gcm",
        password: vp.password || ""
      }]
    };
  } else if (protocol === "socks") {
    settings = {
      servers: [{
        address: server,
        port,
        users: vp.username ? [{ user: vp.username, pass: vp.password || "" }] : []
      }]
    };
  } else if (protocol === "http") {
    settings = {
      servers: [{
        address: server,
        port,
        users: vp.username ? [{ user: vp.username, pass: vp.password || "" }] : []
      }]
    };
  } else if (protocol === "wireguard") {
    settings = {
      secretKey: vp.secretKey || vp.privateKey || "",
      address: [vp.localAddress || "172.16.0.2/32"],
      peers: [{
        publicKey: vp.publicKey || "bmXOC+F1FxEMF9dyiK2H5/1SUtzH0JuVo51h2wPfgyo=",
        endpoint: `${server}:${port}`,
        presharedKey: vp.presharedKey || ""
      }],
      mtu: vp.mtu || 1420,
      reserved: vp.reserved,
      keepalive: vp.keepalive || vp.persistentKeepalive,
      amneziaOptions: vp.amneziaOptions || vp.awg
    };
  } else if (protocol === "masque") {
    settings = {
      privateKey: vp.privateKey || vp["private-key"] || "",
      publicKey: vp.publicKey || vp["public-key"] || "",
      address: [vp.localAddress || vp.address || vp.ip || "172.16.0.2/32"],
      server: `${server}:${port}`,
      mtu: vp.mtu || 1280,
      keepalive: vp.keepalive || vp.persistentKeepalive,
      remoteDns: vp.remoteDNS || vp.remoteDns || (Array.isArray(vp.dns) ? vp.dns[0] : vp.dns)
    };
  }
  return {
    name: remarks,
    protocol,
    outbound: {
      protocol,
      settings,
      streamSettings
    },
    rawProfile: vp
  };
}
function extractXrayLinks(rawProfiles, options = {}) {
  const inputList = Array.isArray(rawProfiles) ? rawProfiles : [rawProfiles];
  const list = options.skipFilter ? inputList : filterAndDeduplicateProxies(inputList, options);
  const results = [];
  for (let i2 = 0; i2 < list.length; i2++) {
    const p = list[i2];
    if (!p) continue;
    if (Array.isArray(p.outbounds)) {
      for (const o of p.outbounds) {
        const proto = String(o.protocol || "").toLowerCase();
        const name = p.remarks || p.name || `Profile ${i2 + 1}`;
        let link = null;
        if (proto === "vless") link = vlessLink(o, name);
        else if (proto === "vmess") link = vmessLink(o, name);
        else if (proto === "trojan") link = trojanLink(o, name);
        else if (proto === "shadowsocks") link = shadowsocksLink(o, name);
        else if (proto === "socks") link = socksLink(o, name);
        else if (proto === "http") link = httpProxyLink(o, name);
        else if (proto === "wireguard") link = wireguardLink(o, name);
        else if (proto === "masque") link = masqueLink(p, name);
        if (!link) {
          link = p.rawUri || p.rawLink || p.link || null;
        }
        if (link) {
          results.push({ name, protocol: proto, link, outbound: o });
        }
      }
      continue;
    }
    try {
      const { name, protocol, outbound, rawProfile } = convertProfileToXrayOutbound(p);
      let link = null;
      if (protocol === "vless") link = vlessLink(outbound, name);
      else if (protocol === "vmess") link = vmessLink(outbound, name);
      else if (protocol === "trojan") link = trojanLink(outbound, name);
      else if (protocol === "shadowsocks") link = shadowsocksLink(outbound, name);
      else if (protocol === "socks") link = socksLink(outbound, name);
      else if (protocol === "http") link = httpProxyLink(outbound, name);
      else if (protocol === "wireguard") link = wireguardLink(outbound, name);
      else if (protocol === "hysteria2") link = hysteria2Link(rawProfile, name);
      else if (protocol === "hysteria") link = hysteriaLink(rawProfile, name);
      else if (protocol === "tuic") link = tuicLink(rawProfile, name);
      else if (protocol === "anytls") link = anytlsLink(rawProfile, name);
      else if (protocol === "naive") link = naiveLink(rawProfile, name);
      else if (protocol === "masque") link = masqueLink(rawProfile, name);
      else if (p.protocol === "v2ray_uri" && p.rawUri) link = p.rawUri;
      else if (p.protocol === "ssh") {
        const u = p.username ? `${encodeURIComponent(p.username)}:${encodeURIComponent(p.password || "")}@` : "";
        link = `ssh://${u}${p.server}:${p.serverPort || 22}#${encodeHash(name)}`;
      }
      if (!link) {
        link = p.rawUri || p.rawLink || p.link || null;
      }
      if (link) {
        results.push({ name, protocol, link, outbound });
      } else if (options.filterBroken === false) {
        const fallbackProto = protocol || p.protocol || "vless";
        const fallbackServer = p.server || p.address || "127.0.0.1";
        const fallbackPort = p.serverPort || p.port || 443;
        const fallbackAuth = p.uuid || p.password || "empty";
        results.push({
          name: name || "Raw-Proxy",
          protocol: fallbackProto,
          link: `${fallbackProto}://${encodeURIComponent(fallbackAuth)}@${fallbackServer}:${fallbackPort}#${encodeHash(name)}`,
          outbound
        });
      }
    } catch {
      if (options.filterBroken === false) {
        const fallbackName = p.name || "Raw-Proxy";
        const fallbackProto = p.protocol || "vless";
        const fallbackLink = p.rawUri || p.rawLink || p.link || `${fallbackProto}://${p.uuid || p.password || "empty"}@${p.server || "127.0.0.1"}:${p.serverPort || 443}#${encodeHash(fallbackName)}`;
        results.push({
          name: fallbackName,
          protocol: fallbackProto,
          link: fallbackLink,
          outbound: null
        });
      }
    }
  }
  return results;
}

// src/parsers/dns_ssh.js

// ==========================================
// منطق پردازش و واکشی سورس‌های اشتراک
// ==========================================
async function fetchViaCloudflareSocket(targetUrl, requestHeaders, maxRedirects = 3) {
  const { connect } = await import("cloudflare:sockets");
  const u = new URL(targetUrl);
  const hostname = u.hostname.replace(/^\[|\]$/g, "");
  const useTls = u.protocol === "https:";
  const port = parseInt(u.port, 10) || (useTls ? 443 : 80);

  const socket = connect(
    { hostname, port },
    { secureTransport: useTls ? "on" : "off", allowHalfOpen: false }
  );

  const pathAndQuery = (u.pathname || "/") + (u.search || "");
  const reqStr = [
    `GET ${pathAndQuery} HTTP/1.1`,
    `Host: ${u.host}`,
    `User-Agent: ${requestHeaders["User-Agent"] || "v2rayNG/1.8.12"}`,
    `Accept: */*`,
    `Accept-Encoding: identity`,
    `Cache-Control: no-cache, no-store, must-revalidate`,
    `Pragma: no-cache`,
    `Connection: close`,
    ``,
    ``
  ].join("\r\n");

  const writer = socket.writable.getWriter();
  await writer.write(new TextEncoder().encode(reqStr));
  writer.releaseLock();

  const reader = socket.readable.getReader();
  const chunks = [];
  let totalLen = 0;
  const deadline = Date.now() + 12000;
  try {
    while (true) {
      const rem = deadline - Date.now();
      if (rem <= 0) throw new Error("Socket read timeout");
      const result = await Promise.race([
        reader.read(),
        new Promise((_, reject) => setTimeout(() => reject(new Error("Socket read timeout")), rem))
      ]);
      if (result.done) break;
      if (result.value && result.value.byteLength > 0) {
        chunks.push(result.value);
        totalLen += result.value.byteLength;
        if (totalLen > 12 * 1024 * 1024) break;
      }
    }
  } finally {
    try { await socket.close(); } catch {}
  }

  const fullBytes = new Uint8Array(totalLen);
  let offset = 0;
  for (const c of chunks) {
    fullBytes.set(c, offset);
    offset += c.byteLength;
  }

  let headerEnd = -1;
  for (let i = 0; i <= fullBytes.length - 4; i++) {
    if (fullBytes[i] === 13 && fullBytes[i + 1] === 10 && fullBytes[i + 2] === 13 && fullBytes[i + 3] === 10) {
      headerEnd = i;
      break;
    }
  }
  if (headerEnd === -1) throw new Error("Invalid HTTP response over socket");

  const headerText = new TextDecoder("latin1").decode(fullBytes.subarray(0, headerEnd));
  let bodyBytes = fullBytes.subarray(headerEnd + 4);
  const headerLines = headerText.split("\r\n");
  const statusMatch = headerLines[0].match(/HTTP\/\d(?:\.\d)?\s+(\d{3})/);
  const status = statusMatch ? parseInt(statusMatch[1], 10) : 0;

  const respHeaders = {};
  for (let i = 1; i < headerLines.length; i++) {
    const colon = headerLines[i].indexOf(":");
    if (colon > 0) {
      const k = headerLines[i].slice(0, colon).trim().toLowerCase();
      const v = headerLines[i].slice(colon + 1).trim();
      respHeaders[k] = v;
    }
  }

  if ([301, 302, 303, 307, 308].includes(status) && respHeaders.location && maxRedirects > 0) {
    const nextUrl = new URL(respHeaders.location, u).toString();
    return fetchViaCloudflareSocket(nextUrl, requestHeaders, maxRedirects - 1);
  }

  if ((respHeaders["transfer-encoding"] || "").toLowerCase().includes("chunked")) {
    const decodedParts = [];
    let decodedLen = 0;
    let pos = 0;
    while (pos < bodyBytes.length) {
      let lineEnd = -1;
      for (let j = pos; j < bodyBytes.length - 1; j++) {
        if (bodyBytes[j] === 13 && bodyBytes[j + 1] === 10) {
          lineEnd = j;
          break;
        }
      }
      if (lineEnd === -1) break;
      const sizeHex = new TextDecoder("latin1").decode(bodyBytes.subarray(pos, lineEnd)).split(";")[0].trim();
      const chunkSize = parseInt(sizeHex, 16);
      pos = lineEnd + 2;
      if (isNaN(chunkSize) || chunkSize <= 0) break;
      const endPos = Math.min(pos + chunkSize, bodyBytes.length);
      const part = bodyBytes.subarray(pos, endPos);
      decodedParts.push(part);
      decodedLen += part.byteLength;
      pos = endPos + 2;
    }
    const merged = new Uint8Array(decodedLen);
    let mOff = 0;
    for (const p of decodedParts) {
      merged.set(p, mOff);
      mOff += p.byteLength;
    }
    bodyBytes = merged;
  }

  const ce = (respHeaders["content-encoding"] || "").toLowerCase().trim();
  if ((ce === "gzip" || ce === "deflate") && typeof DecompressionStream !== "undefined") {
    const ds = new DecompressionStream(ce);
    const ab = await new Response(new Response(bodyBytes).body.pipeThrough(ds)).arrayBuffer();
    bodyBytes = new Uint8Array(ab);
  }

  return {
    ok: status >= 200 && status < 300,
    status,
    text: async () => new TextDecoder("utf-8").decode(bodyBytes)
  };
}

async function fetchSingleSubscription(subUrl, fetchFn = fetch) {
  const normUrl = normalizeSubscriptionUrl(subUrl);
  if (!normUrl) return { url: subUrl, proxies: [], error: "لینک سورس نامعتبر است." };

  const baseHeaders = {
    "Accept": "*/*",
    "Cache-Control": "no-cache, no-store, must-revalidate",
    "Pragma": "no-cache"
  };

  let isIpHost = false;
  try {
    const parsedHost = new URL(normUrl).hostname.replace(/^\[|\]$/g, "");
    isIpHost = /^(\d{1,3}\.){3}\d{1,3}$/.test(parsedHost) || parsedHost.includes(":");
  } catch {}

  const makeFetchOpts = (ua) => {
    const opts = { headers: { ...baseHeaders, "User-Agent": ua } };
    if (fetchFn === fetch && typeof caches !== "undefined") {
      opts.cf = { cacheTtl: 0, cacheEverything: false };
    }
    return opts;
  };

  const tryFetchWithUa = async (ua) => {
    try {
      return { res: await fetchFn(normUrl, makeFetchOpts(ua)), err: null };
    } catch (e) {
      return { res: null, err: e };
    }
  };

  const isRetryableStatus = (s) => !s || [400, 401, 403, 406, 418, 429, 502, 503, 504].includes(s) || s >= 520;

  try {
    const primaryUa = "v2rayNG/1.8.12 (Clash.Meta; Sing-box; UniversalProxyHub)";
    let { res, err: fetchErr } = await tryFetchWithUa(primaryUa);
    let socketErrMsg = "";

    const trySocket = async (ua) => {
      if (fetchFn !== fetch) return null;
      try {
        const sockRes = await fetchViaCloudflareSocket(normUrl, { ...baseHeaders, "User-Agent": ua });
        if (sockRes && sockRes.status > 0) return sockRes;
      } catch (se) {
        socketErrMsg = se?.message || String(se);
      }
      return null;
    };

    // گام ۱: در صورت خطای 403/52x یا قطع اتصال (چه برای آی‌پی و چه دامنه)، تلاش با سوکت مستقیم بدون هدر کلودفلر
    if (!res || (!res.ok && (isIpHost || res.status === 403 || res.status >= 520))) {
      const sockRes = await trySocket(primaryUa);
      if (sockRes && (sockRes.ok || !res)) {
        res = sockRes;
        fetchErr = null;
      }
    }

    // گام ۲: در صورت خطای کلاینت/فایروال، تلاش با User-Agentهای استاندارد کلاینت‌های کلش و v2rayNG
    if (!res || (!res.ok && isRetryableStatus(res.status))) {
      const fallbackUas = ["clash-verge/v2.2.3", "ClashMetaForAndroid/2.11.5.Meta"];
      for (const altUa of fallbackUas) {
        const altAttempt = await tryFetchWithUa(altUa);
        if (altAttempt.res && altAttempt.res.ok) {
          res = altAttempt.res;
          fetchErr = null;
          break;
        }
        if (!altAttempt.res || isIpHost || altAttempt.res.status === 403 || altAttempt.res.status >= 520) {
          const altSock = await trySocket(altUa);
          if (altSock && altSock.ok) {
            res = altSock;
            fetchErr = null;
            break;
          }
        }
      }
    }

    if (fetchErr && !res) {
      throw new Error(socketErrMsg ? `${fetchErr.message} | سوکت: ${socketErrMsg}` : fetchErr.message);
    }

    if (!res.ok) {
      const errDetail = socketErrMsg
        ? `خطای سرور سورس (${res.status} | تلاش جایگزین ناموفق: ${socketErrMsg})`
        : `خطای سرور سورس (${res.status})`;
      return { url: normUrl, proxies: [], error: errDetail };
    }

    const rawText = await res.text();
    if (!rawText || !rawText.trim()) {
      return { url: normUrl, proxies: [], error: "سورس دریافتی خالی بود." };
    }

    const text = rawText.trim();
    let parsedProxies = [];

    // ۱. بررسی فرمت YAML میهومو/کلش
    if (text.includes("proxies:") || (text.includes("name:") && (text.includes("type:") || text.includes("server:")))) {
      try {
        const ym = parseMihomoYaml(text, "Mihomo");
        if (ym && ym.length > 0) parsedProxies = ym;
      } catch (e) {}
    }

    // ۲. بررسی فرمت JSON سینگ‌باکس
    if (parsedProxies.length === 0 && (text.startsWith("{") || text.startsWith("[")) && text.includes("outbounds")) {
      try {
        const sb = parseSingboxJson(text, "Singbox");
        if (sb && sb.length > 0) parsedProxies = sb;
      } catch (e) {}
    }

    // ۳. بررسی فرمت لینک‌های متنی و بیس۶۴
    if (parsedProxies.length === 0) {
      let decodedText = text;
      try {
        const cleanedB64 = text.replace(/\s+/g, "");
        if (!text.includes("://") && /^[A-Za-z0-9+/=_-]+$/.test(cleanedB64)) {
          const normB64 = cleanedB64.replace(/-/g, "+").replace(/_/g, "/");
          decodedText = Buffer.from(normB64, "base64").toString("utf-8");
        }
      } catch (e) {}

      const links = splitConcatenatedLinks(decodedText);
      for (const link of links) {
        try {
          const cfg = parseUriConfig(link);
          if (cfg && cfg.server) {
            parsedProxies.push(cfg);
          }
        } catch (e) {}
      }
    }

    return { url: normUrl, proxies: parsedProxies, error: null };
  } catch (err) {
    return { url: normUrl, proxies: [], error: err.message };
  }
}

async function processSubscription(options) {
  const {
    subsList = [],
    limitTotal = Infinity,
    limits = {},
    priorities = {},
    enableAwg = false,
    enableDedup = true,
    awgParams = { jc: 4, jmin: 40, jmax: 70 },
    fetchFn = fetch
  } = options;

  const targets = subsList && subsList.length > 0 ? subsList : DEFAULT_SUBS;

  const results = await Promise.all(
    targets.map(subUrl => fetchSingleSubscription(subUrl, fetchFn))
  );

  let allRawProxies = [];
  const errors = [];

  for (const r of results) {
    if (r.error) {
      errors.push({ url: r.url, reason: r.error });
    }
    if (r.proxies && r.proxies.length > 0) {
      allRawProxies.push(...r.proxies);
    }
  }

  // فیلتر اولیه پروتکل‌های سازگار در هر ۳ هسته
  allRawProxies = allRawProxies.filter(p => {
    if (!p) return false;
    const proto = (p.type || p.protocol || "").toLowerCase().trim();
    if (DNS_PROTOCOLS.has(proto)) return false;
    return ALLOWED_3WAY_PROTOCOLS.has(proto);
  });

  // پاکسازی، اعتبارسنجی و حذف تکراری‌ها با انجین رسمی
  const dedup = filterAndDeduplicateProxiesWithStats(allRawProxies, {
    filterDuplicates: Boolean(enableDedup),
    filterBroken: true
  });

  let validProxies = dedup.proxies;

  // اعمال تنظیمات سفارشی Amnezia-WG برای کانفیگ‌های WireGuard
  if (enableAwg) {
    validProxies = validProxies.map(p => {
      const proto = (p.type || p.protocol || "").toLowerCase();
      if (proto === "wireguard" || proto === "wg") {
        const copy = { ...p };
        if (copy.v2rayProfile) copy.v2rayProfile = { ...copy.v2rayProfile };
        copy.jc = awgParams.jc || 4;
        copy.jmin = awgParams.jmin || 40;
        copy.jmax = awgParams.jmax || 70;
        if (awgParams.s1) copy.s1 = awgParams.s1;
        if (awgParams.s2) copy.s2 = awgParams.s2;
        if (awgParams.h1) copy.h1 = awgParams.h1;
        if (awgParams.h2) copy.h2 = awgParams.h2;
        if (awgParams.h3) copy.h3 = awgParams.h3;
        if (awgParams.h4) copy.h4 = awgParams.h4;
        return copy;
      }
      return p;
    });
  }

  // گروه‌بندی بر اساس نوع نرمالایز شده پروتکل
  const grouped = {};
  for (const p of validProxies) {
    const proto = normalizeProto(p.type || p.protocol || "unknown");
    if (!grouped[proto]) grouped[proto] = [];
    grouped[proto].push(p);
  }

  // اعمال محدودیت به تفکیک پروتکل
  let filtered = [];
  for (const [proto, list] of Object.entries(grouped)) {
    const lim = limits[proto] !== undefined ? limits[proto] : Infinity;
    if (lim === 0) continue;
    filtered.push(...list.slice(0, lim));
  }

  // مرتب‌سازی بر اساس اولویت مشخص شده برای هر پروتکل
  filtered.sort((a, b) => {
    const protoA = normalizeProto(a.type || a.protocol || "");
    const protoB = normalizeProto(b.type || b.protocol || "");
    const pa = priorities[protoA] ?? 99;
    const pb = priorities[protoB] ?? 99;
    return pa - pb;
  });

  // اعمال سقف تعداد کل
  if (limitTotal && limitTotal > 0 && limitTotal !== Infinity) {
    filtered = filtered.slice(0, limitTotal);
  }

  const finalTypes = {};
  for (const p of filtered) {
    const proto = (p.type || p.protocol || "unknown").toLowerCase();
    finalTypes[proto] = (finalTypes[proto] || 0) + 1;
  }

  return {
    proxies: filtered,
    stats: {
      total: filtered.length,
      types: finalTypes,
      errors: errors
    }
  };
}

function buildProvider(proxies) {
  return "proxies:\n" + proxies.map(p => formatProxyYaml(p)).filter(Boolean).join("\n");
}

// ==========================================
// امنیت و احراز هویت مدیریت (Admin Security)
// ==========================================
async function getAdminPassword(env, kv) {
  if (env && env.ADMIN_PASSWORD) return String(env.ADMIN_PASSWORD).trim();
  if (MEM_ADMIN_PASSWORD) return MEM_ADMIN_PASSWORD;
  if (kv) {
    const p = await kv.get("sys:admin_password");
    if (p) return String(p).trim();
  }
  return null;
}

async function setAdminPassword(password, env, kv) {
  MEM_ADMIN_PASSWORD = password;
  if (kv) {
    await kv.put("sys:admin_password", password);
  }
}

async function isAuthorized(request, env, kv) {
  const adminPass = await getAdminPassword(env, kv);
  if (!adminPass) return true; // اگر رمزی تنظیم نشده اجازه تنظیم اولیه هست

  const authHeader = request.headers.get("x-admin-key") || request.headers.get("Authorization");
  if (authHeader) {
    const cleanAuth = authHeader.replace(/^Bearer\s+/i, "").trim();
    if (cleanAuth === adminPass) return true;
  }

  const cookieHeader = request.headers.get("Cookie") || "";
  const match = cookieHeader.match(/uph_admin_token=([^;]+)/);
  if (match && match[1] === adminPass) return true;

  return false;
}

// ==========================================
// مدیریت ذخیره و بازیابی اسلاگ‌ها در KV / حافظه
// ==========================================
async function getSlugConfig(slug, kv) {
  slug = String(slug || "").trim().toLowerCase();
  if (!slug) return null;
  if (kv) {
    let data = await kv.get(`slug:${slug}`, { type: "json" });
    if (typeof data === "string") {
      try { data = JSON.parse(data); } catch {}
    }
    if (data && typeof data === "object") return data;
  }
  return MEM_SLUGS.get(slug) || null;
}

async function saveSlugConfig(slug, config, kv) {
  slug = String(slug || "").trim().toLowerCase();
  config.slug = slug;
  config.updated_at = Date.now();
  if (kv) {
    await kv.put(`slug:${slug}`, JSON.stringify(config));
    // بروزرسانی ایندکس
    const idx = await getSlugIndex(kv);
    idx.add(slug);
    await kv.put("sys:slug_index", JSON.stringify([...idx]));
  }
  MEM_SLUGS.set(slug, config);
  MEM_SLUG_INDEX.add(slug);
}

async function deleteSlugConfig(slug, kv) {
  slug = String(slug || "").trim().toLowerCase();
  if (kv) {
    await kv.delete(`slug:${slug}`);
    const idx = await getSlugIndex(kv);
    idx.delete(slug);
    await kv.put("sys:slug_index", JSON.stringify([...idx]));
  }
  MEM_SLUGS.delete(slug);
  MEM_SLUG_INDEX.delete(slug);
}

async function getSlugIndex(kv) {
  const set = new Set();
  if (kv) {
    try {
      const listed = await kv.list({ prefix: "slug:" });
      if (listed && listed.keys) {
        for (const k of listed.keys) {
          set.add(k.name.replace(/^slug:/, ""));
        }
      }
    } catch (e) {
      const raw = await kv.get("sys:slug_index", { type: "json" });
      if (Array.isArray(raw)) raw.forEach(s => set.add(s));
    }
  }
  for (const s of MEM_SLUG_INDEX) set.add(s);
  return set;
}

const RESERVED_SYSTEM_PATHS = new Set([
  "favicon.ico", "robots.txt", "health", "diag", "setup", "api", "sub",
  "clash", "singbox", "xray", "b64", "json"
]);


function getHTML(origin) {
  return `<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Universal Proxy Hub | ساب‌کانورتر هوشمند</title>
    <link rel="icon" href="/favicon.ico">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;700;800;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-base: #0a0e17;
            --bg-card: rgba(18, 26, 43, 0.85);
            --bg-card-hover: rgba(26, 38, 64, 0.95);
            --accent-blue: #3b82f6;
            --accent-glow: #60a5fa;
            --accent-cyan: #06b6d4;
            --accent-purple: #8b5cf6;
            --accent-emerald: #10b981;
            --accent-rose: #f43f5e;
            --accent-amber: #f59e0b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --border-color: rgba(255, 255, 255, 0.1);
            --border-focus: rgba(96, 165, 250, 0.5);
            --shadow-glow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Vazirmatn', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-base);
            background-image: 
                radial-gradient(at 0% 0%, rgba(59, 130, 246, 0.15) 0px, transparent 50%),
                radial-gradient(at 100% 100%, rgba(139, 92, 246, 0.15) 0px, transparent 50%),
                radial-gradient(at 50% 50%, rgba(6, 182, 212, 0.08) 0px, transparent 50%);
            background-attachment: fixed;
            color: var(--text-main);
            min-height: 100vh;
            padding: 24px 16px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .container {
            width: 100%;
            max-width: 900px;
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        .header {
            text-align: center;
            padding: 24px 0 12px;
            position: relative;
        }

        .header-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 6px 16px;
            border-radius: 9999px;
            background: rgba(59, 130, 246, 0.1);
            border: 1px solid rgba(59, 130, 246, 0.3);
            color: var(--accent-glow);
            font-size: 13px;
            font-weight: 500;
            margin-bottom: 12px;
            backdrop-filter: blur(8px);
        }

        .header h1 {
            font-size: 28px;
            font-weight: 800;
            background: linear-gradient(135deg, #ffffff 0%, #94a3b8 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 8px;
            letter-spacing: -0.5px;
        }

        .header p {
            color: var(--text-muted);
            font-size: 14px;
            line-height: 1.6;
        }

        /* باکس نمایش خطا با قابلیت کپی */
        .error-banner {
            display: none;
            background: rgba(244, 63, 94, 0.15);
            border: 1px solid rgba(244, 63, 94, 0.4);
            border-radius: 12px;
            padding: 16px;
            backdrop-filter: blur(10px);
            animation: fadeIn 0.3s ease;
        }

        .error-banner-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 8px;
        }

        .error-banner-title {
            color: #fb7185;
            font-weight: 700;
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .btn-copy-error {
            background: rgba(244, 63, 94, 0.3);
            border: 1px solid rgba(244, 63, 94, 0.5);
            color: #ffe4e6;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 12px;
            cursor: pointer;
            transition: all 0.2s;
        }

        .btn-copy-error:hover {
            background: rgba(244, 63, 94, 0.5);
        }

        .error-banner-text {
            color: #fecdd3;
            font-size: 12px;
            font-family: monospace;
            white-space: pre-wrap;
            word-break: break-all;
            direction: ltr;
            text-align: left;
            max-height: 160px;
            overflow-y: auto;
            background: rgba(0, 0, 0, 0.25);
            padding: 8px 12px;
            border-radius: 6px;
        }

        .card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 20px;
            padding: 24px;
            backdrop-filter: blur(16px);
            box-shadow: var(--shadow-glow);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .card:hover {
            border-color: rgba(255, 255, 255, 0.15);
        }

        .card-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 20px;
            padding-bottom: 12px;
            border-bottom: 1px solid var(--border-color);
        }

        .card-title {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 18px;
            font-weight: 700;
            color: var(--text-main);
        }

        .card-title .icon {
            font-size: 20px;
        }

        .auth-bar {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .badge-auth {
            font-size: 12px;
            padding: 4px 10px;
            border-radius: 6px;
            font-weight: 600;
        }

        .badge-auth.logged {
            background: rgba(16, 185, 129, 0.15);
            color: #34d399;
            border: 1px solid rgba(16, 185, 129, 0.3);
        }

        .badge-auth.guest {
            background: rgba(245, 158, 11, 0.15);
            color: #fbbf24;
            border: 1px solid rgba(245, 158, 11, 0.3);
        }

        .form-group {
            margin-bottom: 18px;
        }

        label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            color: var(--text-muted);
            margin-bottom: 8px;
        }

        input[type="text"],
        input[type="password"],
        input[type="number"],
        textarea,
        select {
            width: 100%;
            background: rgba(10, 14, 23, 0.6);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 12px 14px;
            color: var(--text-main);
            font-size: 14px;
            outline: none;
            transition: all 0.2s ease;
        }

        input:focus, textarea:focus, select:focus {
            border-color: var(--accent-glow);
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.2);
            background: rgba(10, 14, 23, 0.9);
        }

        textarea {
            resize: vertical;
            min-height: 90px;
            line-height: 1.5;
            direction: ltr;
            text-align: left;
        }

        .input-hint {
            font-size: 12px;
            color: var(--text-muted);
            margin-top: 6px;
            line-height: 1.4;
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
        }

        @media (max-width: 640px) {
            body {
                padding: 12px 8px;
            }
            .container {
                gap: 16px;
            }
            .header {
                padding: 12px 0 6px;
            }
            .header h1 {
                font-size: 22px;
            }
            .card {
                padding: 16px 12px;
                border-radius: 14px;
            }
            .grid-2 {
                grid-template-columns: 1fr;
                gap: 12px;
            }
            .table-scroll-container {
                max-height: 420px;
            }
            .config-table th {
                font-size: 11px;
                padding: 6px 8px;
            }
            .config-table td {
                padding: 6px 8px;
            }
            .proto-label-box {
                gap: 6px;
            }
            .drag-handle {
                display: none; /* در موبایل به جای درگ، از دکمه‌های لمسی فلش استفاده می‌شود */
            }
            .move-btns {
                flex-direction: row;
                gap: 4px;
            }
            .move-btn {
                min-width: 28px;
                min-height: 28px;
                font-size: 12px;
                padding: 4px 6px;
                display: inline-flex;
                align-items: center;
                justify-content: center;
            }
            .proto-badge-name {
                font-size: 12px;
                font-weight: 600;
            }
            .limit-input {
                max-width: 75px;
                padding: 6px 4px;
                font-size: 12px;
            }
            .btn-action-group {
                flex-direction: column;
            }
            .btn-action-group button {
                width: 100%;
            }
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 20px;
            border-radius: 12px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
            border: none;
            outline: none;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--accent-blue) 0%, #2563eb 100%);
            color: #ffffff;
            box-shadow: 0 4px 14px 0 rgba(37, 99, 235, 0.39);
            width: 100%;
        }

        .btn-primary:hover {
            transform: translateY(-1px);
            box-shadow: 0 6px 20px rgba(37, 99, 235, 0.5);
        }

        .btn-primary:active {
            transform: translateY(0);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--border-color);
            color: var(--text-main);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.1);
        }

        .btn-action {
            padding: 6px 12px;
            font-size: 12px;
            border-radius: 8px;
        }

        .btn-edit {
            background: rgba(59, 130, 246, 0.2);
            color: #93c5fd;
            border: 1px solid rgba(59, 130, 246, 0.4);
        }
        .btn-edit:hover { background: rgba(59, 130, 246, 0.35); }

        .btn-del {
            background: rgba(244, 63, 94, 0.2);
            color: #fca5a5;
            border: 1px solid rgba(244, 63, 94, 0.4);
        }
        .btn-del:hover { background: rgba(244, 63, 94, 0.35); }

        /* بخش مدیریت خروجی‌ها (اسلاگ‌ها) */
        .slugs-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 16px;
        }

        .slug-item {
            background: rgba(10, 14, 23, 0.6);
            border: 1px solid var(--border-color);
            border-radius: 14px;
            padding: 16px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            transition: all 0.2s;
        }

        .slug-item:hover {
            border-color: rgba(96, 165, 250, 0.3);
            background: rgba(10, 14, 23, 0.8);
        }

        .slug-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .slug-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .slug-name {
            font-size: 16px;
            font-weight: 700;
            color: var(--accent-glow);
            direction: ltr;
        }

        .slug-badge {
            font-size: 11px;
            background: rgba(255, 255, 255, 0.08);
            padding: 2px 8px;
            border-radius: 6px;
            color: var(--text-muted);
        }

        .slug-actions {
            display: flex;
            gap: 8px;
        }

        .slug-links-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
            gap: 8px;
            direction: ltr;
        }

        .btn-copy-format {
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 8px 10px;
            color: var(--text-muted);
            font-size: 12px;
            font-weight: 500;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            transition: all 0.2s;
        }

        .btn-copy-format:hover {
            background: rgba(59, 130, 246, 0.15);
            color: var(--text-main);
            border-color: rgba(59, 130, 246, 0.4);
        }

        /* بخش پروتکل‌ها */
        .proto-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 12px;
            margin-top: 12px;
        }

        .proto-card {
            background: rgba(10, 14, 23, 0.4);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 10px 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .proto-name {
            font-size: 13px;
            font-weight: 600;
            text-transform: uppercase;
        }

        .proto-limit {
            width: 80px;
            padding: 6px 8px;
            font-size: 12px;
            text-align: center;
        }

        /* جدول اولویت‌بندی و فیلتر پروتکل‌ها */
        .table-scroll-container {
            max-height: 460px;
            overflow-y: auto;
            border-radius: 12px;
            padding-right: 4px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            background: rgba(0, 0, 0, 0.2);
            margin-top: 8px;
        }
        .table-scroll-container::-webkit-scrollbar {
            width: 6px;
        }
        .table-scroll-container::-webkit-scrollbar-track {
            background: rgba(10, 14, 23, 0.4);
            border-radius: 4px;
        }
        .table-scroll-container::-webkit-scrollbar-thumb {
            background: rgba(59, 130, 246, 0.4);
            border-radius: 4px;
        }
        .table-scroll-container::-webkit-scrollbar-thumb:hover {
            background: rgba(59, 130, 246, 0.7);
        }
        .config-table {
            width: 100%;
            border-collapse: separate;
            border-spacing: 0 6px;
            direction: rtl;
            margin-top: 8px;
        }
        .config-table th {
            color: var(--text-muted);
            font-size: 12px;
            font-weight: 600;
            padding: 8px 12px;
            border-bottom: 1px solid var(--border-color);
        }
        .config-table td {
            background: rgba(10, 14, 23, 0.4);
            padding: 8px 12px;
            transition: all 0.2s;
        }
        .config-table td:first-child {
            border-radius: 0 10px 10px 0;
            border: 1px solid var(--border-color);
            border-left: none;
        }
        .config-table td:last-child {
            border-radius: 10px 0 0 10px;
            border: 1px solid var(--border-color);
            border-right: none;
        }
        .config-table tr.dragging {
            opacity: 0.4;
            background: rgba(59, 130, 246, 0.2);
        }
        .config-table tr.drag-over {
            border-top: 2px solid var(--accent-blue);
        }
        .proto-label-box {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .drag-handle {
            cursor: grab;
            color: var(--text-muted);
            font-size: 16px;
            user-select: none;
        }
        .drag-handle:active { cursor: grabbing; }
        .move-btns {
            display: flex;
            flex-direction: column;
            gap: 2px;
        }
        .move-btn {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--border-color);
            color: var(--text-muted);
            border-radius: 4px;
            cursor: pointer;
            padding: 1px 5px;
            font-size: 9px;
            line-height: 1;
            transition: all 0.2s;
        }
        .move-btn:hover {
            color: #fff;
            background: rgba(59, 130, 246, 0.3);
            border-color: var(--accent-blue);
        }
        .proto-badge-name {
            font-size: 13px;
            font-weight: 700;
            color: var(--text-main);
            letter-spacing: 0.5px;
        }
        .proto-desc {
            display: block;
            font-size: 11px;
            color: var(--text-muted);
            margin-top: 2px;
            font-weight: normal;
        }
        .limit-input {
            width: 100%;
            max-width: 110px;
            padding: 6px 10px;
            background: rgba(10, 14, 23, 0.7);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            color: #fff;
            text-align: center;
            font-weight: 600;
            font-size: 13px;
            outline: none;
            transition: all 0.2s;
        }
        .limit-input:focus {
            border-color: var(--accent-glow);
            box-shadow: 0 0 10px rgba(96, 165, 250, 0.3);
        }

        /* توست پیام */
        .toast {
            position: fixed;
            bottom: 24px;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: rgba(16, 185, 129, 0.9);
            color: #ffffff;
            padding: 10px 20px;
            border-radius: 9999px;
            font-size: 14px;
            font-weight: 600;
            backdrop-filter: blur(8px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            opacity: 0;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            pointer-events: none;
            z-index: 9999;
        }

        .toast.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(8px);
            align-items: center;
            justify-content: center;
            z-index: 1000;
            padding: 16px;
        }

        .modal.open {
            display: flex;
        }

        .modal-content {
            background: #111827;
            border: 1px solid var(--border-color);
            border-radius: 20px;
            max-width: 440px;
            width: 100%;
            padding: 24px;
            box-shadow: var(--shadow-glow);
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
        }

        .modal-title {
            font-size: 18px;
            font-weight: 700;
        }

        .close-btn {
            background: none;
            border: none;
            color: var(--text-muted);
            font-size: 20px;
            cursor: pointer;
        }

        .checkbox-container {
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
            margin-top: 10px;
            font-size: 13px;
            font-weight: 600;
        }

        .checkbox-container input {
            width: 18px;
            height: 18px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- هدر اصلی -->
        <div class="header">
            <div class="header-badge">⚡ نسل جدید کانورتر هوشمند ۳ هسته‌ای</div>
            <h1>Universal Proxy Hub</h1>
            <p>تبدیل و میکس زنده سابسکریپشن‌ها به کلش، سینگ‌باکس و اکس‌ری با لینک کوتاه ایزوله</p>
        </div>

        <!-- باکس گزارش خطای سراسری با دکمه کپی -->
        <div id="global_error_box" class="error-banner">
            <div class="error-banner-header">
                <span class="error-banner-title">⚠️ گزارش خطای سیستم یا عملیات</span>
                <button class="btn-copy-error" onclick="copyGlobalError()">📋 کپی متن کامل خطا</button>
            </div>
            <pre id="global_error_text" class="error-banner-text"></pre>
        </div>

        <!-- کارت ۱: فرم ساخت یا ویرایش خروجی دلخواه -->
        <div class="card">
            <div class="card-header">
                <div class="card-title">
                    <span class="icon">🛠️</span>
                    <span id="form_title_text">ساخت خروجی اختصاصی جدید</span>
                </div>
                <div class="auth-bar">
                    <span id="auth_badge" class="badge-auth guest">در حال بررسی...</span>
                    <button id="btn_auth_modal" class="btn btn-secondary btn-action" onclick="openAuthModal()">🔑 لاگین مدیر</button>
                </div>
            </div>

            <div class="form-group">
                <label for="subs">لینک‌های سورس اشتراک (هر لینک در یک خط):</label>
                <textarea id="subs" placeholder="https://example.com/sub1&#10;https://example.com/sub2"></textarea>
                <div class="input-hint">می‌توانید چندین سورس مختلف را ترکیب کنید؛ هر خروجی کاملاً ایزوله است و سورس‌های شما هرگز در سابسکریپشن‌های عمومی افشا نمی‌شوند.</div>
            </div>

            <div class="grid-2">
                <div class="form-group">
                    <label for="slug">نام اسلاگ دلخواه (لینک کوتاه و نام پروفایل VPN):</label>
                    <input type="text" id="slug" placeholder="مثلاً: vip-mix یا میکس-فری-ساب" dir="auto">
                    <div class="input-hint">آدرس خروجی به صورت /&lt;slug&gt; ساخته می‌شود و همین نام به‌عنوان اسم پروفایل در کلش/اکس‌ری نمایش داده می‌شود.</div>
                </div>
                <div class="form-group">
                    <label for="limit_total">حداکثر تعداد کل کانفیگ‌ها (اختیاری):</label>
                    <input type="number" id="limit_total" placeholder="مثلاً: 100 (خالی = نامحدود)">
                    <div class="input-hint">برای جلوگیری از سنگین شدن کلاینت و کدهای سابسکریپشن.</div>
                </div>
            </div>

            <!-- تنظیمات Amnezia-WG و فیلتر تکراری‌ها -->
            <div class="form-group" style="background: rgba(255,255,255,0.02); padding: 14px; border-radius: 12px; border: 1px solid var(--border-color);">
                <label class="checkbox-container">
                    <input type="checkbox" id="cfg_dedup" checked>
                    <span>حذف هوشمند کانفیگ‌های تکراری (Smart Deduplication)</span>
                </label>
                <div class="input-hint" style="margin-right: 28px;">
                    کانفیگ‌های تکراری با انجین دقیق ورکر به صورت خودکار پالایش می‌شوند تا حجم ساب سبک بماند. اگر می‌خواهید هیچ کانفیگی حذف نشود، تیک را بردارید.
                </div>

                <label class="checkbox-container" style="margin-top: 14px;">
                    <input type="checkbox" id="awg">
                    <span>فعال‌سازی پارامترهای ضد فیلترینگ Amnezia-WG</span>
                </label>
                <div class="input-hint" style="margin-right: 28px;">
                    تزریق مقادیر جک‌پات (Jc, Jmin, Jmax) به کانفیگ‌های وایرگارد جهت دور زدن فیلترینگ شدید پروتکل UDP.
                </div>
            </div>

            <!-- اولویت‌بندی و فیلتر سقف پروتکل‌ها -->
            <div class="form-group" style="background: rgba(255,255,255,0.02); padding: 14px; border-radius: 12px; border: 1px solid var(--border-color); margin-top: 12px;">
                <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 6px;">
                    <label style="display: block; font-weight: 700; margin: 0;">⚡ اولویت‌بندی و محدودیت پروتکل‌ها:</label>
                    <div style="display: flex; gap: 6px; flex-wrap: wrap;">
                        <button type="button" class="btn btn-secondary btn-action" onclick="resetProtocolsToDefault()" style="font-size: 11px; padding: 4px 8px;">🔄 بازنشانی به ترتیب پیش‌فرض</button>
                        <button type="button" class="btn btn-secondary btn-action" onclick="setAllLimits('')" style="font-size: 11px; padding: 4px 8px;">∞ نامحدود کردن همه</button>
                        <button type="button" class="btn btn-secondary btn-action" onclick="setAllLimits('0')" style="font-size: 11px; padding: 4px 8px;">🚫 صفر کردن همه</button>
                    </div>
                </div>
                <div class="input-hint" style="margin-bottom: 8px;">
                    ترتیب پیش‌فرض بر اساس میزان محبوبیت و کاربرد چیده شده است. برای جابجایی سطرها را با ماوس بکشید (Drag &amp; Drop) یا از دکمه‌های ▲ و ▼ استفاده کنید. برای هر پروتکل سقف مشخص کنید (خالی = نامحدود، عدد ۰ = فیلتر و حذف کامل).
                </div>
                
                <div class="table-scroll-container">
                    <table class="config-table">
                        <thead>
                            <tr>
                                <th style="text-align: right; padding-right: 14px;">اولویت و نوع پروتکل</th>
                                <th style="width: 140px; text-align: center;">سقف تعداد (۰ = حذف)</th>
                            </tr>
                        </thead>
                        <tbody id="protocol_table_body"></tbody>
                    </table>
                </div>
            </div>

            <!-- دکمه ثبت / بروزرسانی -->
            <button id="btn_submit_slug" class="btn btn-primary" onclick="processAndSave()">
                <span>🚀 ذخیره و ساخت لینک‌های اختصاصی</span>
            </button>
            <button id="btn_cancel_edit" class="btn btn-secondary" onclick="cancelEdit()" style="display: none; width: 100%; margin-top: 8px;">
                <span>انصراف از ویرایش</span>
            </button>
        </div>

        <!-- کارت ۲: لیست خروجی‌های ذخیره شده (با قابلیت ویرایش و حذف) -->
        <div class="card" id="card_saved_slugs">
            <div class="card-header">
                <div class="card-title">
                    <span class="icon">📁</span>
                    <span>خروجی‌های اختصاصی شما (مدیریت، ویرایش و حذف)</span>
                </div>
                <button class="btn btn-secondary btn-action" onclick="loadSlugsList()">🔄 بروزرسانی لیست</button>
            </div>
            
            <div id="slugs_loading" style="text-align: center; color: var(--text-muted); padding: 20px;">در حال بارگذاری لیست اسلاگ‌ها...</div>
            <div id="slugs_empty" style="text-align: center; color: var(--text-muted); padding: 20px; display: none;">هنوز هیچ خروجی سفارشی ثبت نشده است. اولین خروجی خود را از فرم بالا بسازید!</div>
            <div id="slugs_container" class="slugs-list"></div>
        </div>
    </div>

    <!-- مودال ورود / تنظیم رمز عبور -->
    <div id="auth_modal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <div id="modal_title" class="modal-title">🔑 احراز هویت مدیریت</div>
                <button class="close-btn" onclick="closeAuthModal()">&times;</button>
            </div>
            <p id="modal_desc" style="font-size: 13px; color: var(--text-muted); margin-bottom: 16px; line-height: 1.5;">
                برای ویرایش، مشاهده و حذف خروجی‌ها، رمز عبور مدیریت را وارد کنید.
            </p>
            <div class="form-group">
                <label for="admin_password">رمز عبور مدیر:</label>
                <input type="password" id="admin_password" placeholder="رمز عبور...">
            </div>
            <button id="btn_auth_submit" class="btn btn-primary" onclick="submitAuth()">
                <span>تایید و ورود</span>
            </button>
        </div>
    </div>

    <div id="toast" class="toast">✅ انجام شد!</div>

    <script>
        // گزارش سراسری خطا به کاربر بدون باگ اسکیپ
        window.onerror = function(msg, url, lineNo, columnNo, error) {
            var nl = String.fromCharCode(10);
            showGlobalError("خطای اسکریپت: " + msg + nl + "خط: " + lineNo + ":" + columnNo + (error && error.stack ? nl + error.stack : ""));
            return false;
        };
        window.onunhandledrejection = function(event) {
            showGlobalError("خطای نامتقارن: " + (event.reason ? (event.reason.stack || event.reason) : event));
        };

        function showGlobalError(txt) {
            var box = document.getElementById('global_error_box');
            var pre = document.getElementById('global_error_text');
            if (box && pre) {
                box.style.display = 'block';
                pre.textContent = txt;
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        }

        function copyGlobalError() {
            var pre = document.getElementById('global_error_text');
            if (pre) {
                navigator.clipboard.writeText(pre.textContent).then(function() {
                    showToast('📋 متن کامل خطا کپی شد!');
                }).catch(function() { prompt('متن خطا:', pre.textContent); });
            }
        }

        var origin = window.location.origin;
        var editingSlug = null;

        function getAuthToken() {
            return localStorage.getItem('uph_admin_token') || '';
        }

        function setAuthToken(token) {
            localStorage.setItem('uph_admin_token', token);
            document.cookie = 'uph_admin_token=' + token + '; path=/; max-age=31536000';
        }

        function showToast(msg) {
            var toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.add('show');
            setTimeout(function() { toast.classList.remove('show'); }, 3000);
        }

        function copyText(txt, desc) {
            navigator.clipboard.writeText(txt).then(function() {
                showToast('📋 ' + desc + ' کپی شد!');
            }).catch(function() {
                prompt('کپی دستی:', txt);
            });
        }

        // اولویت‌بندی پیش‌فرض بر اساس سفارش دقیق کاربر بدون توضیحات اضافی
        var DEFAULT_PROTOCOLS = [
            { id: "vless",        name: "VLESS" },
            { id: "trojan",       name: "Trojan" },
            { id: "shadowsocks",  name: "Shadowsocks" },
            { id: "vmess",        name: "VMess" },
            { id: "hysteria2",    name: "Hysteria 2" },
            { id: "masque",       name: "MASQUE" },
            { id: "wireguard",    name: "WireGuard / AWG" },
            { id: "ssh",          name: "SH Tunnel" },
            { id: "anytls",       name: "AnyTLS" },
            { id: "tuic",         name: "TUIC" },
            { id: "shadowtls",    name: "ShadowTLS" },
            { id: "shadowsocksr", name: "ShadowsocksR" },
            { id: "shadowquic",   name: "ShadowQUIC" },
            { id: "socks5",       name: "SOCKS5" },
            { id: "http",         name: "HTTP / HTTPS" },
            { id: "snell",        name: "Snell" },
            { id: "naive",        name: "NaiveProxy" },
            { id: "trusttunnel",  name: "TrustTunnel" },
            { id: "sudoku",       name: "Sudoku" },
            { id: "mieru",        name: "Mieru" },
            { id: "easytier",     name: "EasyTier" },
            { id: "tailscale",    name: "Tailscale" }
        ];

        function resetProtocolsToDefault() {
            initProtocolTable(null, null);
            showToast('🔄 اولویت‌ها به ترتیب محبوب‌ترین پروتکل‌ها بازنشانی شد.');
        }

        function setAllLimits(val) {
            document.querySelectorAll('#protocol_table_body .limit-input').forEach(function(inp) {
                inp.value = val;
            });
            showToast(val === '' ? '∞ تمام پروتکل‌ها نامحدود شدند.' : '🚫 تمام پروتکل‌ها روی ۰ قرار گرفتند.');
        }

        function initProtocolTable(priorities, limits) {
            var tbody = document.getElementById('protocol_table_body');
            if (!tbody) return;
            tbody.innerHTML = '';
            var protos = DEFAULT_PROTOCOLS.slice();
            if (priorities && typeof priorities === 'object') {
                protos.sort(function(a, b) {
                    var pa = priorities[a.id] !== undefined ? priorities[a.id] : 99;
                    var pb = priorities[b.id] !== undefined ? priorities[b.id] : 99;
                    return pa - pb;
                });
            }
            protos.forEach(function(p) {
                var tr = document.createElement('tr');
                tr.className = 'draggable-row';
                tr.draggable = true;
                tr.dataset.protocol = p.id;
                
                var limVal = (limits && limits[p.id] !== undefined) ? limits[p.id] : '';
                
                tr.innerHTML = '<td>' +
                    '<div class="proto-label-box">' +
                        '<span class="drag-handle" title="بکشید و جابجا کنید">☰</span>' +
                        '<div class="move-btns">' +
                            '<button type="button" class="move-btn" onclick="moveRowUp(this)" title="انتقال به بالا">▲</button>' +
                            '<button type="button" class="move-btn" onclick="moveRowDown(this)" title="انتقال به پایین">▼</button>' +
                        '</div>' +
                        '<span class="proto-badge-name">' + p.name + '</span>' +
                    '</div>' +
                '</td>' +
                '<td style="text-align:center;">' +
                    '<input type="number" class="limit-input" placeholder="∞" value="' + limVal + '" min="0">' +
                '</td>';
                tbody.appendChild(tr);
            });
            setupDragAndDrop();
        }

        function moveRowUp(btn) {
            var row = btn.closest('tr');
            if (row && row.previousElementSibling) {
                row.parentNode.insertBefore(row, row.previousElementSibling);
            }
        }

        function moveRowDown(btn) {
            var row = btn.closest('tr');
            if (row && row.nextElementSibling) {
                row.parentNode.insertBefore(row.nextElementSibling, row);
            }
        }

        var draggedItem = null;
        function setupDragAndDrop() {
            document.querySelectorAll('.draggable-row').forEach(function(row) {
                row.addEventListener('dragstart', function(e) {
                    draggedItem = this;
                    setTimeout(function() { if (draggedItem) draggedItem.classList.add('dragging'); }, 0);
                });
                row.addEventListener('dragend', function() {
                    setTimeout(function() {
                        document.querySelectorAll('.draggable-row').forEach(function(r) {
                            r.classList.remove('dragging');
                            r.classList.remove('drag-over');
                        });
                        draggedItem = null;
                    }, 0);
                });
                row.addEventListener('dragover', function(e) { e.preventDefault(); });
                row.addEventListener('dragenter', function(e) {
                    e.preventDefault();
                    if (this !== draggedItem) this.classList.add('drag-over');
                });
                row.addEventListener('dragleave', function() {
                    this.classList.remove('drag-over');
                });
                row.addEventListener('drop', function(e) {
                    this.classList.remove('drag-over');
                    if (this !== draggedItem && draggedItem) {
                        var tbody = this.parentNode;
                        var rows = Array.from(tbody.children);
                        var draggedIndex = rows.indexOf(draggedItem);
                        var targetIndex = rows.indexOf(this);
                        if (draggedIndex < targetIndex) {
                            tbody.insertBefore(draggedItem, this.nextSibling);
                        } else {
                            tbody.insertBefore(draggedItem, this);
                        }
                    }
                });
            });
        }

        // بررسی وضعیت اولیه
        async function checkStatus() {
            try {
                var res = await fetch('/api/status', {
                    headers: { 'x-admin-key': getAuthToken() }
                });
                var data = await res.json();
                var badge = document.getElementById('auth_badge');
                if (data.setupRequired) {
                    badge.className = 'badge-auth guest';
                    badge.textContent = 'نیاز به تعیین رمز اولیه';
                    openAuthModal(true);
                } else if (data.authenticated) {
                    badge.className = 'badge-auth logged';
                    badge.textContent = 'مدیر احراز هویت شده ✅';
                    document.getElementById('btn_auth_modal').textContent = 'تغییر رمز';
                    loadSlugsList();
                } else {
                    badge.className = 'badge-auth guest';
                    badge.textContent = 'کاربر مهمان';
                    document.getElementById('slugs_loading').textContent = '🔒 برای مشاهده و مدیریت لیست خروجی‌ها ابتدا از دکمه بالا لاگین کنید.';
                }
            } catch (e) {
                showGlobalError("خطا در ارتباط با ورکر: " + (e.message || e));
            }
        }

        function openAuthModal(isSetup) {
            var modal = document.getElementById('auth_modal');
            var title = document.getElementById('modal_title');
            var desc = document.getElementById('modal_desc');
            var btn = document.getElementById('btn_auth_submit');
            var passInput = document.getElementById('admin_password');
            passInput.value = '';

            if (isSetup) {
                title.textContent = '🔐 تعیین رمز عبور مدیر ورکر';
                desc.textContent = 'هیچ رمزی برای ورکر تعیین نشده است. لطفاً برای محافظت از سورس‌ها یک رمز مطمئن انتخاب کنید.';
                btn.onclick = submitSetup;
            } else {
                title.textContent = '🔑 ورود به پنل مدیریت';
                desc.textContent = 'جهت مشاهده، ویرایش و حذف اسلاگ‌ها، رمز عبور مدیر را وارد کنید.';
                btn.onclick = submitAuth;
            }
            modal.classList.add('open');
            passInput.focus();
        }

        function closeAuthModal() {
            document.getElementById('auth_modal').classList.remove('open');
        }

        async function submitSetup() {
            var pass = document.getElementById('admin_password').value.trim();
            if (!pass) return alert('رمز عبور الزامی است.');
            try {
                var res = await fetch('/api/setup', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ password: pass })
                });
                var d = await res.json();
                if (!res.ok) throw new Error(d.error || 'خطا در ثبت رمز');
                setAuthToken(pass);
                closeAuthModal();
                showToast('✅ رمز عبور با موفقیت تعیین شد.');
                checkStatus();
            } catch (e) {
                showGlobalError("خطا در تنظیم رمز: " + (e.message || e));
            }
        }

        async function submitAuth() {
            var pass = document.getElementById('admin_password').value.trim();
            if (!pass) return alert('رمز عبور را وارد کنید.');
            try {
                var res = await fetch('/api/auth', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ password: pass })
                });
                var d = await res.json();
                if (!res.ok) throw new Error(d.error || 'رمز عبور اشتباه است.');
                setAuthToken(pass);
                closeAuthModal();
                showToast('✅ با موفقیت وارد شدید.');
                checkStatus();
            } catch (e) {
                showGlobalError("خطا در لاگین: " + (e.message || e));
            }
        }

        // بارگذاری و رندر لیست اسلاگ‌ها بدون باگ کاراکترهای اسکیپ
        async function loadSlugsList() {
            var container = document.getElementById('slugs_container');
            var loading = document.getElementById('slugs_loading');
            var empty = document.getElementById('slugs_empty');
            loading.style.display = 'block';
            empty.style.display = 'none';
            container.innerHTML = '';

            try {
                var res = await fetch('/api/slugs', {
                    headers: { 'x-admin-key': getAuthToken() }
                });
                if (res.status === 401) {
                    loading.textContent = '🔒 برای مشاهده و مدیریت لیست خروجی‌ها باید لاگین کنید.';
                    return;
                }
                var list = await res.json();
                loading.style.display = 'none';
                if (!Array.isArray(list) || list.length === 0) {
                    empty.style.display = 'block';
                    return;
                }

                list.forEach(function(item) {
                    var card = document.createElement('div');
                    card.className = 'slug-item';

                    var header = document.createElement('div');
                    header.className = 'slug-header';

                    var info = document.createElement('div');
                    info.className = 'slug-info';

                    var nameSpan = document.createElement('span');
                    nameSpan.className = 'slug-name';
                    nameSpan.textContent = '/' + item.slug;

                    var badgeCount = document.createElement('span');
                    badgeCount.className = 'slug-badge';
                    badgeCount.textContent = (item.subsCount || 0) + ' سورس';

                    info.appendChild(nameSpan);
                    info.appendChild(badgeCount);

                    if (item.limit_total) {
                        var badgeLimit = document.createElement('span');
                        badgeLimit.className = 'slug-badge';
                        badgeLimit.textContent = 'سقف: ' + item.limit_total;
                        info.appendChild(badgeLimit);
                    }

                    if (item.dedup === false) {
                        var badgeNoDedup = document.createElement('span');
                        badgeNoDedup.className = 'slug-badge';
                        badgeNoDedup.style.color = '#fbbf24';
                        badgeNoDedup.textContent = 'بدون حذف تکراری';
                        info.appendChild(badgeNoDedup);
                    }

                    if (item.awg) {
                        var badgeAwg = document.createElement('span');
                        badgeAwg.className = 'slug-badge';
                        badgeAwg.style.color = '#34d399';
                        badgeAwg.textContent = 'AWG فعال';
                        info.appendChild(badgeAwg);
                    }

                    var actions = document.createElement('div');
                    actions.className = 'slug-actions';

                    var btnEdit = document.createElement('button');
                    btnEdit.className = 'btn btn-action btn-edit';
                    btnEdit.textContent = '✏️ ویرایش';
                    btnEdit.onclick = function() { editSlug(item.slug); };

                    var btnDel = document.createElement('button');
                    btnDel.className = 'btn btn-action btn-del';
                    btnDel.textContent = '🗑️ حذف';
                    btnDel.onclick = function() { deleteSlug(item.slug); };

                    actions.appendChild(btnEdit);
                    actions.appendChild(btnDel);

                    header.appendChild(info);
                    header.appendChild(actions);
                    card.appendChild(header);

                    // ردیف دکمه‌های کپی لینک
                    var grid = document.createElement('div');
                    grid.className = 'slug-links-grid';

                    var encodedSlug = encodeURIComponent(item.slug);
                    var formats = [
                        { label: '⚡ تشخیص هوشمند', path: '/' + encodedSlug, desc: 'لینک هوشمند' },
                        { label: '🐱 کلش (Clash)', path: '/' + encodedSlug + '/clash', desc: 'لینک کلش' },
                        { label: '📦 سینگ‌باکس', path: '/' + encodedSlug + '/singbox', desc: 'لینک سینگ‌باکس' },
                        { label: '🚀 اکس‌ری متن', path: '/' + encodedSlug + '/xray', desc: 'لینک اکس‌ری' },
                        { label: '🔒 بیس۶۴', path: '/' + encodedSlug + '/b64', desc: 'لینک بیس۶۴' }
                    ];

                    formats.forEach(function(fmt) {
                        var btnFmt = document.createElement('button');
                        btnFmt.className = 'btn-copy-format';
                        btnFmt.textContent = fmt.label;
                        btnFmt.onclick = function() { copyText(origin + fmt.path, fmt.desc); };
                        grid.appendChild(btnFmt);
                    });

                    card.appendChild(grid);
                    container.appendChild(card);
                });
            } catch (e) {
                loading.textContent = 'خطا در بارگذاری خروجی‌ها.';
                showGlobalError("خطا در بارگذاری خروجی‌ها: " + (e.message || e));
            }
        }

        async function editSlug(slug) {
            try {
                var res = await fetch('/api/slug/' + encodeURIComponent(slug), {
                    headers: { 'x-admin-key': getAuthToken() }
                });
                var d = await res.json();
                if (!res.ok) throw new Error(d.error || 'یافت نشد');
                var cfg = d.config || {};
                editingSlug = slug;

                var nl = String.fromCharCode(10);
                document.getElementById('subs').value = (cfg.subs || []).join(nl);
                document.getElementById('slug').value = slug;
                document.getElementById('slug').disabled = true;
                document.getElementById('limit_total').value = cfg.limit_total || '';
                document.getElementById('awg').checked = Boolean(cfg.awg);
                document.getElementById('cfg_dedup').checked = (cfg.dedup !== false);
                initProtocolTable(cfg.priorities, cfg.limits);

                document.getElementById('form_title_text').textContent = 'ویرایش خروجی: /' + slug;
                document.getElementById('btn_submit_slug').textContent = '💾 بروزرسانی تغییرات خروجی';
                document.getElementById('btn_cancel_edit').style.display = 'block';

                window.scrollTo({ top: 0, behavior: 'smooth' });
                showToast('در حال ویرایش اسلاگ ' + slug);
            } catch (e) {
                showGlobalError("خطا در بارگذاری برای ویرایش: " + (e.message || e));
            }
        }

        function cancelEdit() {
            editingSlug = null;
            document.getElementById('subs').value = '';
            document.getElementById('slug').value = '';
            document.getElementById('slug').disabled = false;
            document.getElementById('limit_total').value = '';
            document.getElementById('awg').checked = false;
            document.getElementById('cfg_dedup').checked = true;
            initProtocolTable(null, null);

            document.getElementById('form_title_text').textContent = 'ساخت خروجی اختصاصی جدید';
            document.getElementById('btn_submit_slug').textContent = '🚀 ذخیره و ساخت لینک‌های اختصاصی';
            document.getElementById('btn_cancel_edit').style.display = 'none';
        }

        async function deleteSlug(slug) {
            if (!confirm('آیا از حذف خروجی /' + slug + ' اطمینان دارید؟')) return;
            try {
                var res = await fetch('/api/slug/' + encodeURIComponent(slug), {
                    method: 'DELETE',
                    headers: { 'x-admin-key': getAuthToken() }
                });
                var d = await res.json();
                if (!res.ok) throw new Error(d.error || 'خطا در حذف');
                showToast('🗑️ خروجی حذف شد.');
                if (editingSlug === slug) cancelEdit();
                loadSlugsList();
            } catch (e) {
                showGlobalError("خطا در حذف خروجی: " + (e.message || e));
            }
        }

        async function processAndSave() {
            var btn = document.getElementById('btn_submit_slug');
            var subsText = document.getElementById('subs').value.trim();
            var slug = document.getElementById('slug').value.trim().toLowerCase();
            var limitTotal = document.getElementById('limit_total').value.trim();
            var awg = document.getElementById('awg').checked;
            var dedup = document.getElementById('cfg_dedup').checked;

            if (!slug) return alert('لطفاً یک نام اسلاگ وارد کنید.');
            var splitRegex = new RegExp('[' + String.fromCharCode(13) + String.fromCharCode(10) + ']+');
            var subsList = subsText ? subsText.split(splitRegex).map(function(s) { return s.trim(); }).filter(Boolean) : [];

            btn.disabled = true;
            btn.textContent = '⏳ در حال ذخیره و پردازش...';

            var limits = {};
            var priorities = {};
            var pRows = document.querySelectorAll('#protocol_table_body tr');
            pRows.forEach(function(row, idx) {
                var proto = row.dataset.protocol;
                priorities[proto] = idx + 1;
                var val = row.querySelector('.limit-input').value.trim();
                if (val !== "") {
                    limits[proto] = parseInt(val, 10);
                }
            });

            var payload = {
                slug: slug,
                config: {
                    subs: subsList,
                    limit_total: limitTotal ? parseInt(limitTotal) : null,
                    awg: awg,
                    dedup: dedup,
                    limits: limits,
                    priorities: priorities
                }
            };

            try {
                var res = await fetch('/api/slug', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'x-admin-key': getAuthToken()
                    },
                    body: JSON.stringify(payload)
                });
                var d = await res.json();
                if (!res.ok) throw new Error(d.error || 'خطا در ذخیره اسلاگ');

                showToast('🎉 خروجی با موفقیت ذخیره شد!');
                cancelEdit();
                loadSlugsList();
            } catch (e) {
                showGlobalError("خطا در ذخیره خروجی: " + (e.message || e));
            } finally {
                btn.disabled = false;
                btn.textContent = editingSlug ? '💾 بروزرسانی تغییرات خروجی' : '🚀 ذخیره و ساخت لینک‌های اختصاصی';
            }
        }

        window.onload = checkStatus;
    </script>
</body>
</html>`;
}

function getSubDashboardHtml(slug, stats, origin) {
  return `<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>ساب‌اسکریپشن ${slug} | Universal Proxy Hub</title>
    <style>
        body { font-family: sans-serif; background: #0a0e17; color: #f8fafc; padding: 24px; display: flex; justify-content: center; }
        .box { max-width: 600px; width: 100%; background: #121a2b; border: 1px solid rgba(255,255,255,0.1); border-radius: 16px; padding: 24px; }
        h1 { font-size: 20px; color: #60a5fa; margin-bottom: 8px; }
        p { color: #94a3b8; font-size: 13px; line-height: 1.6; }
        .links { display: flex; flex-direction: column; gap: 8px; margin-top: 16px; }
        .link-btn { background: rgba(59,130,246,0.15); border: 1px solid rgba(59,130,246,0.3); color: #93c5fd; padding: 10px 14px; border-radius: 8px; text-decoration: none; font-size: 13px; font-family: monospace; display: flex; justify-content: space-between; }
        .link-btn:hover { background: rgba(59,130,246,0.3); }
    </style>
</head>
<body>
    <div class="box">
        <h1>خروجی ساب‌اسکریپشن: /${slug}</h1>
        <p>تعداد کل کانفیگ‌های فعال: <b>${stats.total || 0}</b></p>
        <p>برای اتصال، یکی از لینک‌های زیر را در کلاینت خود وارد کنید:</p>
        <div class="links">
            <a class="link-btn" href="${origin}/${slug}/clash"><span>🐱 کلش / میهومو (Clash YAML)</span><span>کپی</span></a>
            <a class="link-btn" href="${origin}/${slug}/singbox"><span>📦 سینگ‌باکس (Sing-box JSON)</span><span>کپی</span></a>
            <a class="link-btn" href="${origin}/${slug}/xray"><span>🚀 اکس‌ری متن خام (Xray Raw)</span><span>کپی</span></a>
            <a class="link-btn" href="${origin}/${slug}/b64"><span>🔒 اکس‌ری بیس۶۴ (Xray Base64)</span><span>کپی</span></a>
        </div>
    </div>
</body>
</html>`;
}


// ==========================================
// هندلر اصلی درخواست‌های ورکر کلادفلر
// ==========================================
var index_default = {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    const pathname = url.pathname;
    const origin = url.origin;
    const kv = (env && (env.CONFIG_STORE || env.BOT_KV || env.KV || env.SUBS_KV)) || null;

    // ۱. سرویس فاویکون
    if (pathname === "/favicon.ico") {
      const faviconBase64 = "iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAhklEQVQ4T2NkYGD4z0ABYBw1gGE0DBhGwwBhNAwYRsOAYTQMGEYDAGzQn0H6qCgMAAAAAElFTkSuQmCC";
      return new Response(Uint8Array.from(atob(faviconBase64), c => c.charCodeAt(0)), {
        headers: { "Content-Type": "image/png", "Cache-Control": "public, max-age=86400" }
      });
    }

    // ۲. پایش سلامت
    if (pathname === "/health") {
      return new Response(JSON.stringify({ ok: true, name: "Universal Proxy Hub", time: Date.now() }), {
        headers: { "Content-Type": "application/json" }
      });
    }

    // ۳. بررسی وضعیت احراز هویت اولیه (API: /api/status)
    if (pathname === "/api/status") {
      const adminPass = await getAdminPassword(env, kv);
      const isAuth = await isAuthorized(request, env, kv);
      return new Response(JSON.stringify({
        setupRequired: !adminPass,
        authenticated: isAuth
      }), {
        headers: { "Content-Type": "application/json" }
      });
    }

    // ۴. ثبت رمز عبور اولیه در صورت نبودن رمز (API: /api/setup)
    if (pathname === "/api/setup" && request.method === "POST") {
      const adminPass = await getAdminPassword(env, kv);
      if (adminPass) {
        return new Response(JSON.stringify({ error: "رمز عبور قبلاً تعیین شده است." }), {
          status: 400,
          headers: { "Content-Type": "application/json" }
        });
      }
      try {
        const body = await request.json();
        const newPass = String(body.password || "").trim();
        if (!newPass) {
          return new Response(JSON.stringify({ error: "رمز عبور نمی‌تواند خالی باشد." }), {
            status: 400,
            headers: { "Content-Type": "application/json" }
          });
        }
        await setAdminPassword(newPass, env, kv);
        return new Response(JSON.stringify({ success: true }), {
          headers: { "Content-Type": "application/json" }
        });
      } catch (e) {
        return new Response(JSON.stringify({ error: e.message }), {
          status: 500,
          headers: { "Content-Type": "application/json" }
        });
      }
    }

    // ۵. بررسی لاگین مدیر (API: /api/auth)
    if (pathname === "/api/auth" && request.method === "POST") {
      const adminPass = await getAdminPassword(env, kv);
      try {
        const body = await request.json();
        const inputPass = String(body.password || "").trim();
        if (adminPass && inputPass === adminPass) {
          return new Response(JSON.stringify({ success: true }), {
            headers: { "Content-Type": "application/json" }
          });
        }
        return new Response(JSON.stringify({ error: "رمز عبور اشتباه است." }), {
          status: 401,
          headers: { "Content-Type": "application/json" }
        });
      } catch (e) {
        return new Response(JSON.stringify({ error: e.message }), {
          status: 500,
          headers: { "Content-Type": "application/json" }
        });
      }
    }

    // ۶. دریافت لیست تمام اسلاگ‌ها برای مدیر (API: GET /api/slugs)
    if (pathname === "/api/slugs" && request.method === "GET") {
      const auth = await isAuthorized(request, env, kv);
      if (!auth) {
        return new Response(JSON.stringify({ error: "دسترسی غیرمجاز." }), {
          status: 401,
          headers: { "Content-Type": "application/json" }
        });
      }
      const slugKeys = await getSlugIndex(kv);
      const list = [];
      for (const sk of slugKeys) {
        const cfg = await getSlugConfig(sk, kv);
        if (cfg) {
          list.push({
            slug: sk,
            subsCount: cfg.subs ? cfg.subs.length : 0,
            limit_total: cfg.limit_total || null,
            dedup: cfg.dedup !== false,
            awg: Boolean(cfg.awg),
            updated_at: cfg.updated_at || null
          });
        }
      }
      return new Response(JSON.stringify(list), {
        headers: { "Content-Type": "application/json" }
      });
    }

    // ۷. دریافت جزئیات یک اسلاگ خاص برای ویرایش (API: GET /api/slug/:slug)
    if (pathname.startsWith("/api/slug/") && request.method === "GET") {
      const auth = await isAuthorized(request, env, kv);
      if (!auth) {
        return new Response(JSON.stringify({ error: "دسترسی غیرمجاز." }), {
          status: 401,
          headers: { "Content-Type": "application/json" }
        });
      }
      const rawTarget = pathname.slice("/api/slug/".length);
      let targetSlug = rawTarget;
      try { targetSlug = decodeURIComponent(rawTarget); } catch {}
      targetSlug = targetSlug.trim().toLowerCase();
      const cfg = await getSlugConfig(targetSlug, kv);
      if (!cfg) {
        return new Response(JSON.stringify({ error: "اسلاگ یافت نشد." }), {
          status: 404,
          headers: { "Content-Type": "application/json" }
        });
      }
      return new Response(JSON.stringify({ slug: targetSlug, config: cfg }), {
        headers: { "Content-Type": "application/json" }
      });
    }

    // ۸. ذخیره یا بروزرسانی اسلاگ (API: POST /api/slug)
    if (pathname === "/api/slug" && request.method === "POST") {
      const auth = await isAuthorized(request, env, kv);
      if (!auth) {
        return new Response(JSON.stringify({ error: "دسترسی غیرمجاز." }), {
          status: 401,
          headers: { "Content-Type": "application/json" }
        });
      }
      try {
        const body = await request.json();
        const slug = (body.slug || "").trim().toLowerCase();
        if (!slug || RESERVED_SYSTEM_PATHS.has(slug)) {
          return new Response(JSON.stringify({ error: "نام اسلاگ رزرو شده یا نامعتبر است." }), {
            status: 400,
            headers: { "Content-Type": "application/json" }
          });
        }

        let config = {};
        if (body.configQuery) {
          const q = new URLSearchParams(body.configQuery);
          config.subs = q.get("subs") ? q.get("subs").split(",").map(s => s.trim()).filter(Boolean) : [];
          config.limit_total = q.get("limit_total") ? parseInt(q.get("limit_total")) : null;
          config.dedup = q.get("dedup") !== "0";
          config.awg = q.get("awg") === "1";
          config.awg_jc = q.get("awg_jc") ? parseInt(q.get("awg_jc")) : 4;
          config.awg_jmin = q.get("awg_jmin") ? parseInt(q.get("awg_jmin")) : 40;
          config.awg_jmax = q.get("awg_jmax") ? parseInt(q.get("awg_jmax")) : 70;
          config.limits = {};
          config.priorities = {};
          for (const proto of ALLOWED_3WAY_PROTOCOLS) {
            if (q.has(`limit_${proto}`)) config.limits[proto] = parseInt(q.get(`limit_${proto}`));
            if (q.has(`prio_${proto}`)) config.priorities[proto] = parseInt(q.get(`prio_${proto}`));
          }
        } else {
          config = body.config || {};
          if (body.url) {
            config.subs = [body.url];
          }
        }

        await saveSlugConfig(slug, config, kv);

        const encodedSlugOut = encodeURIComponent(slug);
        return new Response(JSON.stringify({
          success: true,
          slug,
          links: {
            smart: `${origin}/${encodedSlugOut}`,
            clash: `${origin}/${encodedSlugOut}/clash`,
            singbox: `${origin}/${encodedSlugOut}/singbox`,
            xray: `${origin}/${encodedSlugOut}/xray`,
            b64: `${origin}/${encodedSlugOut}/b64`
          }
        }), {
          headers: { "Content-Type": "application/json" }
        });
      } catch (e) {
        return new Response(JSON.stringify({ error: e.message }), {
          status: 500,
          headers: { "Content-Type": "application/json" }
        });
      }
    }

    // ۹. حذف یک اسلاگ (API: DELETE /api/slug/:slug)
    if (pathname.startsWith("/api/slug/") && request.method === "DELETE") {
      const auth = await isAuthorized(request, env, kv);
      if (!auth) {
        return new Response(JSON.stringify({ error: "دسترسی غیرمجاز." }), {
          status: 401,
          headers: { "Content-Type": "application/json" }
        });
      }
      const rawDelTarget = pathname.slice("/api/slug/".length);
      let targetSlug = rawDelTarget;
      try { targetSlug = decodeURIComponent(rawDelTarget); } catch {}
      targetSlug = targetSlug.trim().toLowerCase();
      await deleteSlugConfig(targetSlug, kv);
      return new Response(JSON.stringify({ success: true, slug: targetSlug }), {
        headers: { "Content-Type": "application/json" }
      });
    }

    // ۱۰. صفحه اصلی (داشبورد ژنراتور وب)
    if (pathname === "/" || pathname === "") {
      return new Response(getHTML(origin), {
        headers: { "Content-Type": "text/html; charset=utf-8" }
      });
    }

    // ۱۱. بررسی مسیرهای سفارشی یا استاندارد
    const pathParts = pathname.split("/").filter(Boolean).map(seg => {
      try { return decodeURIComponent(seg); } catch { return seg; }
    });
    let targetSlug = null;
    let formatParam = url.searchParams.get("format");

    if (pathParts.length === 1) {
      const part = pathParts[0].toLowerCase();
      if (part === "sub") {
        // استاندارد /sub
      } else if (["clash", "singbox", "xray", "b64", "json"].includes(part)) {
        formatParam = part;
      } else {
        // نام اسلاگ سفارشی مستقیم: /:slug
        targetSlug = part;
      }
    } else if (pathParts.length >= 2) {
      if (pathParts[0].toLowerCase() === "sub") {
        targetSlug = pathParts[1].toLowerCase();
      } else {
        targetSlug = pathParts[0].toLowerCase();
        const subAction = pathParts[1].toLowerCase();
        if (["clash", "singbox", "xray", "b64", "json"].includes(subAction)) {
          formatParam = subAction;
        }
      }
    }

    // بارگذاری کانفیگ اسلاگ در صورت وجود
    let slugConfig = null;
    if (targetSlug) {
      slugConfig = await getSlugConfig(targetSlug, kv);
      if (!slugConfig && !url.searchParams.has("subs") && !url.searchParams.has("url") && !url.searchParams.has("sub")) {
        slugConfig = { subs: DEFAULT_SUBS };
      }
    }

    // تشخیص کلاینت از روی User-Agent
    const ua = (request.headers.get("User-Agent") || "").toLowerCase();
    let finalFormat = formatParam;

    if (!finalFormat) {
      if (ua.includes("clash") || ua.includes("meta") || ua.includes("stash") || ua.includes("flclash") || ua.includes("bettbox")) {
        finalFormat = "clash";
      } else if (ua.includes("sing-box") || ua.includes("singbox") || ua.includes("hiddify") || ua.includes("nekobox") || ua.includes("sfa") || ua.includes("sfi")) {
        finalFormat = "singbox";
      } else if (ua.includes("v2ray") || ua.includes("xray") || ua.includes("streisand") || ua.includes("v2box") || ua.includes("shadowrocket")) {
        finalFormat = "xray";
      } else if (ua.includes("mozilla") || ua.includes("chrome") || ua.includes("safari")) {
        finalFormat = "html";
      } else {
        finalFormat = "clash";
      }
    }

    // گردآوری پارامترهای پردازش
    let subsList = [];
    const queryUrls = [
      ...url.searchParams.getAll("subs"),
      ...url.searchParams.getAll("sub"),
      ...url.searchParams.getAll("url")
    ];
    if (queryUrls.length > 0) {
      subsList = queryUrls.flatMap(s => s.split(/[\r\n,]+/)).map(s => s.trim()).filter(Boolean);
    } else if (slugConfig?.subs?.length > 0) {
      subsList = slugConfig.subs;
    } else {
      subsList = DEFAULT_SUBS;
    }

    const limitTotal = parseInt(url.searchParams.get("limit_total") || slugConfig?.limit_total) || Infinity;
    const enableAwg = url.searchParams.get("awg") === "1" || slugConfig?.awg === true;
    const enableDedup = url.searchParams.get("dedup") !== "0" && slugConfig?.dedup !== false;
    const awgParams = {
      jc: parseInt(url.searchParams.get("awg_jc") || slugConfig?.awg_jc) || 4,
      jmin: parseInt(url.searchParams.get("awg_jmin") || slugConfig?.awg_jmin) || 40,
      jmax: parseInt(url.searchParams.get("awg_jmax") || slugConfig?.awg_jmax) || 70
    };

    const limits = {};
    const priorities = {};
    for (const proto of ALLOWED_3WAY_PROTOCOLS) {
      const limVal = url.searchParams.get(`limit_${proto}`) ?? slugConfig?.limits?.[proto];
      if (limVal !== undefined && limVal !== "" && limVal !== null) {
        limits[proto] = parseInt(limVal);
      }
      const prioVal = url.searchParams.get(`prio_${proto}`) ?? slugConfig?.priorities?.[proto];
      if (prioVal !== undefined && prioVal !== "" && prioVal !== null) {
        priorities[proto] = parseInt(prioVal);
      }
    }

    try {
      // اجرای پردازش سورس‌ها
      const processed = await processSubscription({
        subsList,
        limitTotal,
        limits,
        priorities,
        enableAwg,
        enableDedup,
        awgParams
      });

      // در صورت درخواست فرمت JSON (آمار)
      if (finalFormat === "json") {
        return new Response(JSON.stringify(processed.stats), {
          headers: { "Content-Type": "application/json" }
        });
      }

      // در صورت مشاهده در مرورگر (داشبورد سابسکریپشن بدون افشای سورس‌ها)
      if (finalFormat === "html") {
        const displaySlug = url.searchParams.get("title") || slugConfig?.title || targetSlug || "سفارشی";
        return new Response(getSubDashboardHtml(displaySlug, processed.stats, origin), {
          headers: { "Content-Type": "text/html; charset=utf-8" }
        });
      }

      // هدرهای استاندارد سابسکریپشن برای تمام کلاینت‌ها
      const profileTitle = url.searchParams.get("title") || slugConfig?.title || targetSlug || "";
      const commonHeaders = {
        "profile-update-interval": "24",
        "cache-control": "no-cache, no-store, must-revalidate"
      };
      if (profileTitle) {
        commonHeaders["profile-title"] = "base64:" + Buffer.from(String(profileTitle), "utf8").toString("base64");
      }

      const subFileSlug = targetSlug || "subscription";
      const safeAsciiSlug = subFileSlug.replace(/[^a-zA-Z0-9._-]/g, "_").replace(/^[_-]+|[_-]+$/g, "").replace(/_+/g, "_") || "subscription";
      const utf8TitleName = profileTitle || safeAsciiSlug;
      const makeDisp = (ext) => `inline; filename="${safeAsciiSlug}${ext}"; filename*=UTF-8''${encodeURIComponent(utf8TitleName + ext)}`;

      // خروجی کلش / میهومو
      if (finalFormat === "clash") {
        const outputMode = url.searchParams.get("output") || slugConfig?.output || "config";
        if (outputMode === "provider") {
          return new Response(buildProvider(processed.proxies), {
            headers: {
              ...commonHeaders,
              "Content-Type": "text/yaml; charset=utf-8",
              "content-disposition": makeDisp(".yaml")
            }
          });
        }
        return new Response(buildMihomoConfig(processed.proxies), {
          headers: {
            ...commonHeaders,
            "Content-Type": "text/yaml; charset=utf-8",
            "content-disposition": makeDisp(".yaml")
          }
        });
      }

      // خروجی سینگ‌باکس
      if (finalFormat === "singbox") {
        return new Response(buildSingboxConfig(processed.proxies), {
          headers: {
            ...commonHeaders,
            "Content-Type": "application/json; charset=utf-8",
            "content-disposition": makeDisp(".json")
          }
        });
      }

      // خروجی متنی اکس‌ری (Raw Xray Links)
      const xrayItems = extractXrayLinks(processed.proxies, { skipFilter: true });
      const rawText = xrayItems.map(x => x.link).filter(Boolean).join("\n") + "\n";

      // خروجی بیس۶۴ اکس‌ری
      if (finalFormat === "b64") {
        const b64Body = Buffer.from(rawText).toString("base64");
        return new Response(b64Body, {
          headers: {
            ...commonHeaders,
            "Content-Type": "text/plain; charset=utf-8",
            "content-disposition": makeDisp("_b64.txt")
          }
        });
      }

      // خروجی پیش‌فرض اکس‌ری
      return new Response(rawText, {
        headers: {
          ...commonHeaders,
          "Content-Type": "text/plain; charset=utf-8",
          "content-disposition": makeDisp(".txt")
        }
      });

    } catch (e) {
      return new Response(`خطا در پردازش سابسکریپشن: ${e.message}`, {
        status: 500,
        headers: { "Content-Type": "text/plain; charset=utf-8" }
      });
    }
  }
};

export {
  index_default as default
};
