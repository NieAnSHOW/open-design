# export-moments.js 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 build-moments.js 重构为处理器模式工具 export-moments.js:校验 moments 宣传图 HTML(画布约定),一条命令导出 2160×2160 方形 PNG。

**Architecture:** 单目录多文件,零 npm 依赖。`export-moments.js` 是 CLI 入口(默认动作 = 校验+导出);`lib/validate.js` 负责结构/尺寸/资源校验;`lib/export.js` 负责 od export + sips 裁剪;`lib/cli.js` 解析参数并编排。测试用 Node 内置 `node:test`。

**Tech Stack:** Node.js(要求 ≥18,内置 `node:test`、`fs`、`child_process`)、macOS `sips`、od CLI(经 `OD_NODE_BIN`/`OD_BIN`/`OD_PROJECT_ID`)。

**Spec:** `docs/superpowers/specs/2026-08-05-export-moments-design.md`

## Global Constraints

- 零 npm 依赖;CLI 手写解析。
- 硬校验失败仅跳过该文件,其余文件继续;全部失败 → 退出码非 0。
- 尺寸硬校验:html/body 宽高必须为 1080px,容差 ±1px。
- 结构硬校验:恰好 1 个 `.canvas` 且 `.wrap` 在其内部;`.fx-noise` 与 `.fx-vignette` 均存在。
- 资源缺失 = 软警告,继续导出。
- 导出尺寸 = 1080 × `--scale`(默认 2 → 2160×2160),先 `od export` 4:3 原图,再 `sips -c S S --cropOffset 0 0` 裁剪。
- 输出文件名与 HTML 同名(扩展名 .png),默认 HTML 同目录;`--out-dir` 可改。
- 调用 `od` 一律通过 `"$OD_NODE_BIN" "$OD_BIN"`;`OD_PROJECT_ID` 传给 `--project`。
- 脚本更名:删除 `build-moments.js`,新增 `export-moments.js`。

---

### Task 1: lib/validate.js — 画布校验器

**Files:**
- Create: `lib/validate.js`
- Create: `test/validate.test.js`
- Create: `test/fixtures/valid-canvas.html`
- Create: `test/fixtures/wrong-size.html`
- Create: `test/fixtures/missing-overlays.html`

**Interfaces:**
- Consumes: 无(独立纯函数模块)
- Produces:
  - `validateHtml(htmlText) → {ok: boolean, errors: string[], warnings: string[]}`
    - `errors`:硬校验失败条目(尺寸不符/结构缺失),`ok=false` 时非空
    - `warnings`:本地资源缺失条目,不参与 `ok`
  - `validateFile(filePath) → {ok, errors, warnings}` — 读文件后调用 `validateHtml`
  - 校验规则(Global Constraints 中列出的硬/软规则)

- [ ] **Step 1: 写失败的测试**

`test/fixtures/valid-canvas.html`:

```html
<!doctype html><html lang="zh-CN"><head><meta charset="UTF-8"><title>t</title>
<style>html, body { width: 1080px; height: 1080px; overflow: hidden; }</style>
</head><body>
<div class="canvas"><div class="wrap"><p>内容</p></div></div>
<div class="fx-noise"></div><div class="fx-vignette"></div>
</body></html>
```

`test/fixtures/wrong-size.html`:同上,但 `width: 1000px; height: 900px;`。
`test/fixtures/missing-overlays.html`:同 valid,但删除 `.fx-noise` 与 `.fx-vignette` 两个 div。
`test/fixtures/valid-canvas.html` 中额外加入 `<img src="assets/worker-website-qr.png" alt="">`,用于测试资源存在性(需在测试内解析路径;测试资源引用不存在的 `assets/nope.png` 用例通过内联 HTML 字符串构造)。

`test/validate.test.js`:

```js
const { test } = require("node:test");
const assert = require("node:assert");
const fs = require("node:fs");
const path = require("node:path");
const { validateHtml, validateFile } = require("../lib/validate.js");

const FIX = path.join(__dirname, "fixtures");

test("valid canvas passes with no errors", () => {
  const html = fs.readFileSync(path.join(FIX, "valid-canvas.html"), "utf8");
  const r = validateHtml(html);
  assert.equal(r.ok, true);
  assert.deepEqual(r.errors, []);
});

test("wrong html/body size is a hard error", () => {
  const html = fs.readFileSync(path.join(FIX, "wrong-size.html"), "utf8");
  const r = validateHtml(html);
  assert.equal(r.ok, false);
  assert.ok(r.errors.some((e) => /1080/.test(e)));
});

test("missing fx overlays is a hard error", () => {
  const html = fs.readFileSync(path.join(FIX, "missing-overlays.html"), "utf8");
  const r = validateHtml(html);
  assert.equal(r.ok, false);
  assert.ok(r.errors.some((e) => /fx-noise|fx-vignette/.test(e)));
});

test("missing local asset is a warning, not a hard error", () => {
  const html = fs.readFileSync(path.join(FIX, "valid-canvas.html"), "utf8") +
    '<img src="assets/nope.png" alt="">';
  const r = validateHtml(html);
  assert.equal(r.ok, true);
  assert.ok(r.warnings.some((w) => /nope\.png/.test(w)));
});

test("validateFile reads and validates a real file", () => {
  const r = validateFile(path.join(FIX, "valid-canvas.html"));
  assert.equal(r.ok, true);
  assert.deepEqual(r.errors, []);
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `node --test test/validate.test.js`
Expected: FAIL(模块 `../lib/validate.js` 不存在,`MODULE_NOT_FOUND`)

- [ ] **Step 3: 实现 validate.js**

```js
"use strict";
/* lib/validate.js — moments 宣传图 HTML 画布校验(纯函数,无 IO 副作用) */
const fs = require("node:fs");
const path = require("node:path");

const CANVAS_W = 1080;
const CANVAS_H = 1080;
const TOL = 1; // 像素容差

/* 从 CSS 文本提取 html/body 的宽高数字(单位 px)。 */
function extractCanvasSize(cssText) {
  const wm = cssText.match(/width\s*:\s*(\d+(?:\.\d+)?)px/);
  const hm = cssText.match(/height\s*:\s*(\d+(?:\.\d+)?)px/);
  return { w: wm ? Number(wm[1]) : null, h: hm ? Number(hm[1]) : null };
}

/* 提取 <style> 块文本;无 style 块返回 ""。 */
function extractCss(htmlText) {
  const m = htmlText.match(/<style[^>]*>([\s\S]*?)<\/style>/i);
  return m ? m[1] : "";
}

/* 收集本地相对资源引用(src/href,排除 http/https/data/mailto/#)。 */
function collectLocalAssets(htmlText, baseDir) {
  const out = [];
  const re = /(?:src|href)\s*=\s*"([^"]+)"/g;
  let m;
  while ((m = re.exec(htmlText)) !== null) {
    const ref = m[1];
    if (/^(?:https?:|data:|mailto:|#|\/)/.test(ref)) continue;
    if (!/\.(?:png|jpe?g|gif|webp|svg|ico)$/i.test(ref)) continue;
    const p = path.resolve(baseDir, ref);
    if (!fs.existsSync(p)) out.push(ref);
  }
  return out;
}

/**
 * 校验 HTML 文本。
 * @returns {{ok: boolean, errors: string[], warnings: string[]}}
 */
function validateHtml(htmlText, baseDir) {
  const errors = [];
  const warnings = [];

  const css = extractCss(htmlText);

  // 1) 尺寸硬校验(html/body 1080×1080,容差 1px)
  const { w, h } = extractCanvasSize(css);
  if (w === null || h === null) {
    errors.push("CSS 中未找到 html/body 宽高声明");
  } else {
    if (Math.abs(w - CANVAS_W) > TOL) errors.push(`画布宽度 ${w}px ≠ ${CANVAS_W}px`);
    if (Math.abs(h - CANVAS_H) > TOL) errors.push(`画布高度 ${h}px ≠ ${CANVAS_H}px`);
  }

  // 2) 结构硬校验:恰好 1 个 .canvas,.wrap 在其中,收尾元素存在
  const canvasRe = /class="canvas"/g;
  const canvasCount = (htmlText.match(canvasRe) || []).length;
  if (canvasCount !== 1) errors.push(`.canvas 数量为 ${canvasCount},应为 1`);
  if (!/class="canvas"[\s\S]*class="wrap"/.test(htmlText)) {
    errors.push(".wrap 未位于 .canvas 内部");
  }
  if (!/class="fx-noise"/.test(htmlText)) errors.push("缺少 .fx-noise 收尾元素");
  if (!/class="fx-vignette"/.test(htmlText)) errors.push("缺少 .fx-vignette 收尾元素");

  // 3) 资源软校验
  if (baseDir) {
    for (const ref of collectLocalAssets(htmlText, baseDir)) {
      warnings.push(`本地资源缺失: ${ref}`);
    }
  }

  return { ok: errors.length === 0, errors, warnings };
}

/**
 * 校验文件。
 * @returns {{ok: boolean, errors: string[], warnings: string[]}}
 */
function validateFile(filePath) {
  const html = fs.readFileSync(filePath, "utf8");
  return validateHtml(html, path.dirname(filePath));
}

module.exports = { validateHtml, validateFile, extractCanvasSize, collectLocalAssets };
```

- [ ] **Step 4: 运行测试确认通过**

Run: `node --test test/validate.test.js`
Expected: 5/5 PASS

- [ ] **Step 5: 提交**

```bash
git add lib/validate.js test/validate.test.js test/fixtures/
git commit -m "feat: add canvas validation for moments HTML"
```

---

### Task 2: lib/export.js — 导出器(od export + sips)

**Files:**
- Create: `lib/export.js`

**Interfaces:**
- Consumes: 环境变量 `OD_NODE_BIN`、`OD_BIN`、`OD_PROJECT_ID`(Task 3 传入)
- Produces:
  - `exportFile({file, scale = 2, outDir = null, env = process.env}) → Promise<{ok: boolean, outPath?: string, error?: string}>`
  - `buildSipsArgs(scale) → string[]`(纯函数,便于测试:`-c <S> <S> --cropOffset 0 0`)
  - `defaultOutPath(file, outDir) → string`(纯函数:`<outDir 或同目录>/<basename>.png`)
  - 内部:临时文件 `os.tmpdir()/export-moments-<basename>-<rand>.raw.png`;成功后删除

- [ ] **Step 1: 写失败的测试**

`test/export.test.js`:

```js
const { test } = require("node:test");
const assert = require("node:assert");
const path = require("node:path");
const { buildSipsArgs, defaultOutPath } = require("../lib/export.js");

test("buildSipsArgs: default scale 2 → 2160 square", () => {
  assert.deepEqual(buildSipsArgs(2), ["-c", "2160", "2160", "--cropOffset", "0", "0"]);
});

test("buildSipsArgs: scale 1 → 1080 square", () => {
  assert.deepEqual(buildSipsArgs(1), ["-c", "1080", "1080", "--cropOffset", "0", "0"]);
});

test("defaultOutPath: same dir as html", () => {
  const p = defaultOutPath("/a/b/moments-promo-03-v2.html", null);
  assert.equal(p, path.join("/a/b", "moments-promo-03-v2.png"));
});

test("defaultOutPath: outDir override", () => {
  const p = defaultOutPath("/a/b/moments-promo-03-v2.html", "/out");
  assert.equal(p, path.join("/out", "moments-promo-03-v2.png"));
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `node --test test/export.test.js`
Expected: FAIL(`../lib/export.js` 不存在)

- [ ] **Step 3: 实现 export.js**

```js
"use strict";
/* lib/export.js — od export + sips 裁剪,输出方形宣传图 PNG */
const fs = require("node:fs");
const os = require("node:os");
const path = require("node:path");
const { execFile } = require("node:child_process");
const { promisify } = require("node:util");

const execFileP = promisify(execFile);
const random = () => Math.random().toString(36).slice(2, 8);

function buildSipsArgs(scale) {
  const size = String(1080 * scale);
  return ["-c", size, size, "--cropOffset", "0", "0"];
}

function defaultOutPath(file, outDir) {
  const base = path.basename(file).replace(/\.html$/i, "") + ".png";
  return outDir ? path.join(outDir, base) : path.join(path.dirname(file), base);
}

function requireEnv(env) {
  const missing = [];
  for (const k of ["OD_NODE_BIN", "OD_BIN", "OD_PROJECT_ID"]) {
    if (!env[k]) missing.push(k);
  }
  return missing;
}

/**
 * 导出单个 HTML 为方形 PNG。
 * @returns {Promise<{ok: boolean, outPath?: string, error?: string}>}
 */
async function exportFile({ file, scale = 2, outDir = null, env = process.env }) {
  const missing = requireEnv(env);
  if (missing.length) {
    return { ok: false, error: `缺少环境变量: ${missing.join(", ")}` };
  }
  if (!fs.existsSync(file)) {
    return { ok: false, error: `文件不存在: ${file}` };
  }

  const outPath = defaultOutPath(file, outDir);
  const tmpRaw = path.join(os.tmpdir(), `export-moments-${random()}-${path.basename(file)}.raw.png`);

  try {
    await execFileP(env.OD_NODE_BIN, [env.OD_BIN, "export", file, "--project", env.OD_PROJECT_ID, "--format", "image", "--out", tmpRaw]);
    if (!fs.existsSync(tmpRaw)) {
      return { ok: false, error: "od export 未产出临时图片" };
    }
    await execFileP("sips", [...buildSipsArgs(scale), tmpRaw, "--out", outPath]);
    return { ok: true, outPath };
  } catch (err) {
    return { ok: false, error: err.message || String(err) };
  } finally {
    fs.rmSync(tmpRaw, { force: true });
  }
}

module.exports = { exportFile, buildSipsArgs, defaultOutPath, requireEnv };
```

- [ ] **Step 4: 运行测试确认通过**

Run: `node --test test/export.test.js`
Expected: 4/4 PASS

- [ ] **Step 5: 提交**

```bash
git add lib/export.js test/export.test.js
git commit -m "feat: add export pipeline (od export + sips crop)"
```

---

### Task 3: export-moments.js — CLI 入口(校验+导出编排)

**Files:**
- Create: `export-moments.js`
- Delete: `build-moments.js`

**Interfaces:**
- Consumes: `lib/validate.js` 的 `validateFile`;`lib/export.js` 的 `exportFile`
- Produces: 可执行 CLI(见下方用法)

- [ ] **Step 1: 写失败的测试**

`test/cli.test.js`:

```js
const { test } = require("node:test");
const assert = require("node:assert");
const path = require("node:path");
const { parseArgs, runCheck } = require("../export-moments.js");

test("parseArgs: bare files → default action export", () => {
  const a = parseArgs(["moments-promo-03-v2.html"]);
  assert.equal(a.action, "export");
  assert.deepEqual(a.files, ["moments-promo-03-v2.html"]);
  assert.equal(a.scale, 2);
  assert.equal(a.outDir, null);
});

test("parseArgs: check subcommand", () => {
  const a = parseArgs(["check", "a.html", "b.html"]);
  assert.equal(a.action, "check");
  assert.deepEqual(a.files, ["a.html", "b.html"]);
});

test("parseArgs: export with flags", () => {
  const a = parseArgs(["export", "--scale", "1", "--out-dir", "out/", "x.html"]);
  assert.equal(a.action, "export");
  assert.equal(a.scale, 1);
  assert.equal(a.outDir, "out/");
  assert.deepEqual(a.files, ["x.html"]);
});

test("parseArgs: no files → usage error", () => {
  const a = parseArgs([]);
  assert.equal(a.error, true);
});

test("runCheck: valid file → ok", () => {
  const r = runCheck(path.join(__dirname, "fixtures", "valid-canvas.html"));
  assert.equal(r.ok, true);
});

test("runCheck: wrong-size file → not ok with errors", () => {
  const r = runCheck(path.join(__dirname, "fixtures", "wrong-size.html"));
  assert.equal(r.ok, false);
  assert.ok(r.errors.length > 0);
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `node --test test/cli.test.js`
Expected: FAIL(`./export-moments.js` 不存在)

- [ ] **Step 3: 实现 CLI**

`export-moments.js` 内容(要点,完整实现见文件):

```js
#!/usr/bin/env node
"use strict";
/* export-moments.js — Trading Worker 朋友圈宣传图:校验 + 导出 2160×2160 PNG */
const path = require("node:path");
const { validateFile } = require("./lib/validate.js");
const { exportFile } = require("./lib/export.js");

const USAGE = `用法:
  node export-moments.js [check|export] [文件…] [--scale N] [--out-dir <dir>]

  check                仅校验画布约定,不导出
  export(默认)          校验通过后导出 2160×2160 方形 PNG
  --scale N            输出边长 = 1080×N,默认 2(2160×2160)
  --out-dir <dir>      输出目录,默认与 HTML 同目录
  示例:
  node export-moments.js moments-promo-03-v2.html
  node export-moments.js check moments-promo-01.html
  node export-moments.js export --scale 1 --out-dir out/ moments-promo-02-v2.html`;

function parseArgs(argv) {
  const out = { action: "export", files: [], scale: 2, outDir: null, error: false };
  const rest = [...argv];
  if (rest[0] === "check" || rest[0] === "export") out.action = rest.shift();
  while (rest.length) {
    const a = rest.shift();
    if (a === "--scale") out.scale = Number(rest.shift() || NaN);
    else if (a === "--out-dir") out.outDir = rest.shift();
    else if (a.startsWith("-")) { out.error = true; out.badFlag = a; }
    else out.files.push(a);
  }
  if (!Number.isFinite(out.scale) || out.scale < 1) out.error = true;
  if (!out.files.length) out.error = true;
  return out;
}

function runCheck(file) {
  return validateFile(file);
}

async function main() {
  const args = parseArgs(process.argv.slice(2));
  if (args.error) {
    console.error(USAGE);
    process.exit(2);
  }
  let anyFail = false;
  for (const file of args.files) {
    const r = runCheck(file);
    for (const w of r.warnings) console.warn(`⚠ ${file}: ${w}`);
    if (!r.ok) {
      anyFail = true;
      console.error(`✗ ${file}: 校验失败`);
      for (const e of r.errors) console.error(`    - ${e}`);
      continue;
    }
    if (args.action === "check") {
      console.log(`✓ ${file}: 校验通过${r.warnings.length ? `(警告 ${r.warnings.length})` : ""}`);
      continue;
    }
    const res = await exportFile({ file, scale: args.scale, outDir: args.outDir });
    if (res.ok) console.log(`✓ ${file}: → ${res.outPath}`);
    else { anyFail = true; console.error(`✗ ${file}: ${res.error}`); }
  }
  process.exit(anyFail ? 1 : 0);
}

if (require.main === module) main().catch((e) => { console.error(e); process.exit(1); });

module.exports = { parseArgs, runCheck };
```

(注:Step 3 要求将上述要点按完整实现写入文件,含顶部 `#!/usr/bin/env node` 与上述全部逻辑;`main()` 仅在 `require.main === module` 时执行,便于测试导入。)

- [ ] **Step 4: 运行测试确认通过**

Run: `node --test test/cli.test.js`
Expected: 6/6 PASS

- [ ] **Step 5: 删除旧脚本**

```bash
rm build-moments.js
```

- [ ] **Step 6: 提交**

```bash
git add export-moments.js test/cli.test.js
git rm build-moments.js
git commit -m "refactor: replace build-moments generator with export-moments processor CLI"
```

---

### Task 4: 端到端冒烟验证(真实文件 + 真实导出)

**Files:**
- 无新建文件(仅运行验证)

**Interfaces:**
- Consumes: Task 1–3 产物;`OD_NODE_BIN`/`OD_BIN`/`OD_PROJECT_ID`(会话已注入)
- Produces: 验证记录(见各步骤 Expected)

- [ ] **Step 1: 全量单测**

Run: `node --test test/`
Expected: 15 项断言全部 PASS(5 + 4 + 6)

- [ ] **Step 2: check 真实文件(03-v2,含 assets 引用)**

Run: `node export-moments.js check moments-promo-03-v2.html`
Expected: `✓ moments-promo-03-v2.html: 校验通过`(无警告,assets/ 三个二维码与 logo 均存在)

- [ ] **Step 3: check 旧 01 模板**

Run: `node export-moments.js check moments-promo-01.html`
Expected: `✓` 通过(暗色模板同样满足画布约定)

- [ ] **Step 4: 完整导出(默认 scale 2)**

Run: `node export-moments.js moments-promo-03-v2.html`
Expected:
- 输出 `✓ moments-promo-03-v2.html: → <dir>/moments-promo-03-v2.png`
- 产物尺寸 2160×2160:
  `sips -g pixelWidth -g pixelHeight moments-promo-03-v2.png`
  两行均为 `2160`
- 与既有截图视觉一致(可打开对比,不要求像素级相同)

- [ ] **Step 5: 错误路径验证**

Run:
```bash
# 尺寸不符 → 跳过并报错(用临时副本模拟)
cp moments-promo-03-v2.html /tmp/wrong-size.html
sed -i '' 's/width: 1080px/width: 900px/' /tmp/wrong-size.html
node export-moments.js /tmp/wrong-size.html
```
Expected: `✗ /tmp/wrong-size.html: 校验失败` + 画布宽度错误,退出码 1

Run:
```bash
node export-moments.js --scale 1 --out-dir /tmp/out-moments moments-promo-03-v2.html
sips -g pixelWidth -g pixelHeight /tmp/out-moments/moments-promo-03-v2.png
```
Expected: 1080×1080,`--out-dir` 生效

- [ ] **Step 6: 清理临时文件并提交**

```bash
rm -f /tmp/wrong-size.html; rm -rf /tmp/out-moments
```
(无代码变更时无需提交;如有,提交)

---

## 自审结果

- **Spec 覆盖**:决策 1–8 全部映射到任务——处理器模式(Task 3 CLI)、显式传参(Task 3 parseArgs)、尺寸不符终止(Task 1 + Task 3 跳过)、结构校验保持(Task 1)、资源软警告(Task 1 + Task 3 ⚠ 输出)、2160 一次到位(Task 2 + Task 3 --scale)、移除生成器(Task 3 Step 5)、更名 export-moments.js(Task 3)。
- **无占位符**:所有代码块均为可直接落地的完整内容。
- **类型一致性**:`validateFile` 返回 `{ok, errors, warnings}` 在 Task 1/3 一致;`exportFile({file, scale, outDir, env})` 返回 `{ok, outPath?, error?}` 在 Task 2/3 一致;`parseArgs`/`runCheck` 在 Task 3 测试与实现一致。

## Provenance

Formalized by Open Design from candidate 8ba6331f-b1ec-4de2-a8ba-d2b2f7360608.
