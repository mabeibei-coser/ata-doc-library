# A800 文档自动预览图（前 3 页截图）

> 触发：用户反馈"前端文档无预览，Word/PDF 也需要预览前 3 页，或系统自动截前 3 页图作为预览"

## 目标

admin 上传 PDF/Word/PPT 时，后端自动把前 3 页转成 PNG 存到 doc-previews/，
写进 `documents.preview_json`。前台不改逻辑（已支持 preview 数组渲染）。

## 用户已对齐的决策

1. **覆盖范围**：PDF + Word + PPT（全做）
2. **生成时机**：admin 上传时同步生成（admin 等 2-5 秒）
3. **存量数据**：写一次性脚本回填

## 技术路线

| 类型 | 转换链路 | 依赖 |
|---|---|---|
| PDF | pdfjs-dist 解析 → @napi-rs/canvas 渲染 → PNG | npm（跨平台） |
| Word/PPT | LibreOffice soffice → PDF → 走上面链路 | 系统级（人工装） |

**降级规则**：admin 上传 Word/PPT 但本机没装 LibreOffice → 跳过自动截图，返回成功（attachment 仍上传），admin 可手动补预览图。

## Phase 拆解

- **Phase 1**（模型执行）：装 npm 依赖、写 `lib/previewGenerator.js`（含 PDF 路径 + LibreOffice 路径 + 自动 detect）
- **Phase 2**（模型执行）：改 `server.js` `/api/admin/upload` 路由，在 multer 之后调用 generatePreviews，把生成的预览图合并到 `result.preview`（admin 显式上传的优先）
- **Phase 3**（模型执行）：写 `scripts/backfill-previews.mjs` 回填脚本（dry-run 模式 + 实跑模式）
- **Phase 4**（模型执行）：本机起 dev 服，模拟 admin 接口上传一份 PDF 测试链路
- **Phase 5**（人工 + 模型）：用户确认后跑回填脚本（实跑）
- **Phase 6**（人工，阻塞）：本机装 LibreOffice → Word/PPT 自动转才生效（不装的话只走 PDF）
- **Phase 7**（人工，阻塞）：部署到服务器（红灯，单独走 tencent-deploy；服务器也要装 LibreOffice + 中文字体）

## 验收点

- [ ] admin 上传 PDF → 自动生成最多 3 张 PNG 预览，前台详情页显示
- [ ] admin 同时上传 PDF + 手动预览图 → 用手动预览图（不被覆盖）
- [ ] admin 上传 Word/PPT 且本机有 LibreOffice → 自动生成预览
- [ ] admin 上传 Word/PPT 且本机无 LibreOffice → 上传成功，无预览（日志提示）
- [ ] 回填脚本 dry-run 列出待处理清单
- [ ] 回填脚本实跑后，库里旧 PDF 都补上预览图

## 已知风险

- pdfjs-dist v4+ 在 Node 18+ 跑 ESM 要注意 worker 配置（用 legacy build / disableWorker）
- @napi-rs/canvas 预编译二进制要匹配 Node ABI（npm install 自动选）
- LibreOffice 转 PPT 中文乱码：服务器要装中文字体（部署阶段处理）
- 截图生成慢（PDF 大文件 / 高分辨率）：限制宽度（如 1200px）、限页数（3）
- 同时多人上传：每次 spawn LibreOffice 进程隔离，但要给 outdir 用临时目录防互相覆盖

## 不做的事

- 不做异步生成 / 任务队列（admin 上传量低，同步阻塞 5 秒可接受）
- 不做 Excel 截图（前台已有 SheetJS 内嵌渲染；"消防1"那个空白是 bug 但单独 case 修）
- 不修改 admin-hub 那边的 UI（admin 现在已经能上传 preview，只是不传时由后端兜底）

## Progress

- 2026-06-03 11:00 写完 plan，开始 Phase 1
- 2026-06-03 11:15 Phase 1 完成：装 pdfjs-dist@6 + @napi-rs/canvas，写 lib/previewGenerator.js（PDF 路径 + LibreOffice detect + 失败静默降级）
- 2026-06-03 11:20 Phase 2 完成：server.js `/api/admin/upload` 注入 generatePreviews，admin 没传 preview 时兜底
- 2026-06-03 11:25 Phase 3 完成：写 scripts/backfill-previews.mjs（默认 dry-run，--apply 真跑，--id 指定单条）
- 2026-06-03 11:35 Phase 4 完成（本机验证）：
  - 手写 5 页测试 PDF → generatePreviews 出 3 张 PNG（268ms，每张 ~18KB）
  - admin upload API：HTTP 200，preview 数组带回，文件落 data/doc-previews/ 可读
  - /api/preview/:name → HTTP 200 image/png
  - 创建 doc #17，前端浏览器加载详情，3 张 1200×1553 PNG 全部显示
  - bug 修复：pdfjs v6 destroy() 移到 loadingTask；指定 standardFontDataUrl 消 warning
- Phase 5/6/7 待用户操作

## 已修复的 bug
- pdfjs-dist v6 `PDFDocumentProxy.destroy()` 已废弃，改 `loadingTask.destroy()`
- pdfjs 默认 Helvetica 缺字体打 warning → 用 `node_modules/pdfjs-dist/standard_fonts/` 兜底
