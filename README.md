<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="theme-color" content="#2563eb">
<title>汽车工程系 · 纪检部周表</title>
<style>
:root{
  --primary:#2563eb;--bg:#f1f5f9;--card:#fff;
  --text:#0f172a;--muted:#64748b;--border:#e2e8f0;
  --shadow:0 2px 10px rgba(15,23,42,.06);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0}
body{
  font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif;
  background:var(--bg);color:var(--text);font-size:14px;line-height:1.5;
  -webkit-font-smoothing:antialiased;
  max-width:480px;margin:0 auto;position:relative;
  padding-bottom:calc(66px + env(safe-area-inset-bottom));
}
.topbar{
  position:sticky;top:0;z-index:50;
  background:linear-gradient(135deg,#1e40af,#2563eb 60%,#3b82f6);
  color:#fff;padding:14px 16px;
  padding-top:calc(14px + env(safe-area-inset-top));
  box-shadow:0 4px 16px rgba(37,99,235,.25);
}
.topbar-inner{display:flex;align-items:center;justify-content:space-between;gap:8px}
.brand{display:flex;align-items:center;gap:10px;min-width:0}
.brand-logo{
  width:38px;height:38px;border-radius:11px;background:rgba(255,255,255,.2);
  display:flex;align-items:center;justify-content:center;flex-shrink:0;
  font-size:18px;font-weight:700;border:1px solid rgba(255,255,255,.25);
}
.brand-title{font-size:16px;font-weight:700;letter-spacing:.5px;white-space:nowrap}
.brand-sub{font-size:11px;opacity:.82;margin-top:1px;white-space:nowrap}
.week-picker{position:relative;display:inline-flex;align-items:center;flex-shrink:0}
.week-select{
  -webkit-appearance:none;appearance:none;
  background:rgba(255,255,255,.18);color:#fff;
  border:1px solid rgba(255,255,255,.28);
  border-radius:999px;padding:5px 24px 5px 12px;
  font-size:12px;font-weight:600;outline:none;cursor:pointer;
  font-family:inherit;max-width:140px;
}
.week-select option{color:#0f172a;background:#fff;font-weight:500}
.week-arrow{
  position:absolute;right:10px;font-size:10px;pointer-events:none;opacity:.9;
}
.page{padding:12px}
.tabbar{
  position:fixed;left:50%;transform:translateX(-50%);bottom:0;
  width:100%;max-width:480px;z-index:50;display:flex;
  background:rgba(255,255,255,.97);
  border-top:1px solid var(--border);
  padding-bottom:env(safe-area-inset-bottom);
}
.tab{
  flex:1;border:none;background:none;padding:8px 0 10px;
  display:flex;flex-direction:column;align-items:center;gap:2px;
  color:var(--muted);font-size:11px;font-weight:500;cursor:pointer;
  font-family:inherit;
}
.tab svg{width:22px;height:22px;stroke-width:1.8}
.tab.active{color:var(--primary)}
.tab.active svg{stroke-width:2.2}
.stat-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-bottom:14px}
.stat-card{background:var(--card);border-radius:14px;padding:14px;box-shadow:var(--shadow)}
.stat-num{font-size:22px;font-weight:700;color:var(--primary)}
.stat-label{font-size:11px;color:var(--muted);margin-top:2px}
.section-title{
  font-size:13px;font-weight:700;color:var(--muted);
  margin:18px 0 8px;padding-left:2px;letter-spacing:.5px;
}
.cls-card{
  background:var(--card);border-radius:14px;padding:14px;
  box-shadow:var(--shadow);margin-bottom:10px;cursor:pointer;
  transition:transform .15s;
}
.cls-card:active{transform:scale(.985)}
.cls-head{display:flex;align-items:center;justify-content:space-between;gap:8px}
.cls-name{font-size:15px;font-weight:700}
.rank-chip{
  font-size:11px;font-weight:600;color:var(--primary);
  background:#eff6ff;padding:2px 8px;border-radius:999px;white-space:nowrap;
}
.cls-sub{font-size:12px;color:var(--muted);margin-top:2px}
.bar{height:8px;background:#e5e7eb;border-radius:4px;overflow:hidden;margin-top:6px}
.bar>i{display:block;height:100%;border-radius:4px;background:linear-gradient(90deg,#60a5fa,#2563eb);transition:width .4s}
.search-wrap{position:relative;margin-bottom:12px}
.search{
  width:100%;border:1px solid var(--border);background:var(--card);
  border-radius:12px;padding:11px 14px 11px 38px;font-size:14px;
  outline:none;color:var(--text);font-family:inherit;
}
.search:focus{border-color:var(--primary);box-shadow:0 0 0 3px rgba(37,99,235,.12)}
.search-icon{position:absolute;left:12px;top:50%;transform:translateY(-50%);color:var(--muted)}
.empty{text-align:center;color:var(--muted);padding:40px 0;font-size:13px}
.back-btn{
  border:none;background:none;color:var(--primary);font-size:14px;
  font-weight:600;padding:6px 0 10px;cursor:pointer;font-family:inherit;
}
.detail-hero{
  background:linear-gradient(135deg,#1e40af,#2563eb);
  color:#fff;border-radius:16px;padding:18px;margin-bottom:14px;
  box-shadow:0 6px 20px rgba(37,99,235,.25);
}
.detail-name{font-size:17px;font-weight:700}
.detail-teacher{font-size:12px;opacity:.85;margin-top:2px}
.detail-note{font-size:11px;opacity:.75;margin-top:10px}
.dept-block{background:var(--card);border-radiu
