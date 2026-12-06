# Syllable Lab · 音节拼读面板 + 音节拼词题

把 `index-english-card.html` 里的音节拆分与跟读能力，接进词光（Word Atlas）词卡插画下方的空白区，并给每个新词加一道音节拼词题。

## 面板能力

- 按拼读规则拆分音节，并用词条自带的英美音标做重读短元音校准
- 每个音节显示自己的音标片段，主重音用金色 `ˈ` 标出
- 单词上方的音标按音节拆开，每段用对应音节的颜色；点/播放某一拍时同步高亮该段
- 点击任意音节：把该音节的 IPA 拆成音素，按顺序播放**下载好的音标录音**
  - `/pɑː/` → `p` + `ɑː`
  - `/dʒɔɪ/` → `dʒ` + `ɔɪ`
  - `/sɝː/`（美音 circle）→ `s` + `ɜː` + `r`
- 「逐拍跟读」：逐拍拼读音素，最后放整词真人录音连读
- 初次见面卡自动播放也走同一顺序：先逐拍（蓝色按钮的内容），全部播完后再放整词录音（音标行对应的发音）
- 播放某一拍时，大单词按音节切开的对应字母同步点亮；平时保持正常文字颜色（深色主题为白色）
- 逐拍拼完后播放整词录音时，整个单词作为一条连续高亮带点亮，读完恢复白色
- 单音节词：先逐音素拼一遍，再放整词录音（按钮显示「跟读整词」）
- 颜色、圆角、字号、深浅主题全部使用现有 token

> 关键约束：**不切单词录音**。音节声音来自 `public/atlas/phonemes/` 的音标库；整词录音只在最后连读时使用。

## 音标读音库

`public/atlas/phonemes/` 里有 46 个英式音标录音（47 个国际音标去掉本项目用不到的 `/x/`），下载自公开仓库 [`xiaozhah/phoneme_audio`](https://github.com/xiaozhah/phoneme_audio) 的 `<symbol>_isolation.mp3`。该仓库页面注明音频取自牛津词典。

下载后离线做一次切片，把每个音标裁到有效发声区间，并写入 `index.json`：

```json
{
  "ɪ": { "file": "ɪ_isolation.mp3", "start": 0.05, "end": 0.31, "volume": 1 }
}
```

运行时只按音标查表、播放这个区间，不再分析或切割任何单词录音。

### 重建音标库

```bash
node scripts/download-phoneme-audio.mjs   # 下载 46 个原始 mp3（可重复执行）
node scripts/build-phoneme-index.mjs      # 裁掉首尾静音，生成 index.json
npx tsx scripts/audit-phonemes.mts        # 检查词库 53 个音标符号是否都有录音
```

切片规则在 `scripts/build-phoneme-index.mjs`：

- 10ms RMS 包络，6% 峰值作为发声阈值
- 首尾各留 20/50ms 余量
- 辅音按类别限长（塞音 0.14s、塞擦音 0.20s、擦音 0.24s、鼻音 0.18s、近音 0.20s），避免把拖长的鼻音/擦音整段塞进音节
- 振幅只做衰减（音量 ≤ 1），不强行放大安静的擦音

### 英美音标兜底

词库没有单独录制的美音卷舌元音，按最接近的音素序列拼：

| 音标 | 实际播放 |
| --- | --- |
| `ɝ` / `ɝː` | `ɜː` + `r` |
| `ɚ` | `ə` + `r` |
| `ɑ` | `ɑː` |
| `ɔ` | `ɔː` |
| `ɔɪ`（旧库缺文件时） | `ɔː` + `ɪ` |

长元音 `ɑː/ɔː/ɜː/iː/uː` 会保留长度标记再查表；`ɡ` 统一映射到 `g`。

## 新词必做：音节拼词题

新词的学习流程从「intro → 识别题」改成「intro → 音节拼词」：

1. 正确单词按音节拆开（例如 `suc·ceed`）。
2. 从同首字母/相近长度的干扰词里取 1–4 个词，按音节拆成误导块。
3. 按词长和音节数决定总块数：单音节 4 块，双音节短词 6 块，双音节长词及以上 8 块。
4. 学习者在音节槽里按顺序拼出单词，全部填满后点「拼好了」；点击已填槽可取回该块，「重排」清空。
5. 数字键 1–8 选块，`Backspace` 撤销，`Enter` 提交；这是该词的首次作答，会计入 FSRS。
6. 答错会照常插入一道复习题，词卡反馈里显示正确单词和发音。

> 拼写判定的两个边界情况已处理：
> - 提交时读取输入框的**实时 DOM 值**，不再只读 React state。输入法/快速回车导致最后一个字母还没同步时，不会再把正确的单词判错。
> - `compositionstart/end` 期间按 Enter 不提交，等输入法把字母真正写进输入框后再判分。
> - 答错时，槽位回显**你实际输入的字母**（错误位置标红，`title` 给出正确字母），下方反馈仍显示正确单词；不会再把你的错误输入替换成正确拼写，造成“明明拼对了却判错”的错觉。

## 大单词与音节卡联动

大单词（`.headword`）按 `splitSyllables` 的结果切成 `.headword-seg`，只有拼回去与单词完全一致时才分段，避免异常拆词破坏显示：

- 默认 `color: inherit`，深色主题下就是正常白色
- 某一拍播放时，对应字母加上该拍的颜色和柔和底色
- 逐拍结束后的整词录音阶段，`WHOLE_WORD` 状态让整个单词套一条连续的金色高亮带
- 播放结束或停止时，所有字母恢复白色
- 每段颜色与下方音节卡、上方音标段共用 `SYLLABLE_COLORS`

初次见面卡进入时，`EntryView` 把 `settings.autoplay` 传给 `SyllableLab`；面板等 320ms 后调用与「逐拍跟读」相同的 `run()`，所以不会出现“先整词、后音节”的顺序。

## 音标按音节高亮

单词上方的 `Pronounce` 不再显示整段音标，而是用 `splitSyllables` + `buildIpaParts` 拆成音节段：

- `succeed` 显示为 `/sək · ˈsiːd/`
- 两段分别使用对应音节卡片的 ochre / sky 色
- 点击或逐拍播放 `ceed` 时，`ˈsiːd` 这一段同步加上 sky 软底高亮
- 播放结束自动清除高亮
- 英美音标都存在时，只高亮当前口音那一侧

## 接入位置

`src/ui/EntryView.tsx` 里把原来的插画包进 `.entry-visual`，在插画下方渲染面板：

```tsx
<div className="entry-visual">
  <div className="entry-art">
    <Illustration ... />
  </div>
  <SyllableLab key={entry.id} entry={entry} onActive={setActiveSyllable} />
</div>
```

这样 Learn 的「初次见面」页和词条详情 Sheet 都会出现面板；移动端自动变成单列。

## 星图稳定性

查看图鉴的「星图视图」时，整张星图默认不再自己慢慢旋转：

- 右侧控制栏新增「自动旋转」开关，默认关闭，选择会记在 `word-atlas:galaxy-spin`
- 开启后全景星图缓慢旋转；鼠标移入星图时自动暂停，移出后恢复，避免星星从指针下跑掉、无法悬停选词
- 首次进入播一次星尘旋入动画；之后切回星图直接是稳定画面（`skipIntro`）
- 重新挂载时只有拿到有效画布尺寸才初始化镜头距离，避免 0×0 尺寸把视角拉近、标签飞出屏幕
- 拖拽灵敏度下调（yaw 0.004 / pitch 0.0035），俯仰角最低 0.32，避免把星系压成一条线导致标签投影乱飞
- 修复拖拽时在窗口外松开鼠标导致 `pointerup` 丢失的问题：后续无按键的移动会立即结束拖拽并恢复悬停；窗口失焦、页面隐藏也会清理拖拽状态，不再出现“鼠标一动星图就抽搐、无法选中单词”
- 悬停词卡改为跟随鼠标的普通浮层：显示在指针上方，靠近边缘自动翻转并限制在可视区；去掉 `sheet-pop` 飞入动画，改为淡入；`pointer-events: none` 不再抢鼠标事件，不会压住指针导致提示闪烁
- 小尺寸装饰星图（今日页）仍保留轻微自转

## 文件

| 文件 | 说明 |
| --- | --- |
| `src/lib/syllable.ts` | 音节拆分、IPA 分段、重音定位、音素解析（保留长音标记） |
| `src/lib/syllable.test.ts` | node:test 用例（常用词、IPA 校准、音标分段） |
| `src/lib/syllable-sound.ts` | 音标查表、英美变体展开、下载音频的 URL 与播放区间 |
| `src/lib/audio-slice.ts` | 解码时长兜底与录音包络工具（不再用于切音节） |
| `src/lib/audio.ts` | `playAudioRange` 播放音标切片；媒体元素出声，WebAudio 只解码 |
| `src/ui/SyllableLab.tsx` | 面板组件、音素序列播放与高亮同步 |
| `src/ui/syllablePalette.ts` | 音节卡片与音标段共用的四色 |
| `src/ui/EntryView.tsx` | 接入点（插画 + 面板 + 音标按音节高亮） |
| `src/store/store.ts` | `QuizKind` 增加 `build`，`Step` 增加 `parts` |
| `src/store/session.ts` | `buildPuzzle` 生成音块；新词改为 intro + 拼词 |
| `src/store/session.test.ts` | 音块数量、正确块完整性测试 |
| `src/pages/Learn.tsx` | 拼词题的提示、槽位、音块、键盘和判分接入 |
| `src/styles/app.css` | `.entry-visual`、`.sl-*`、`.build-*` 样式与响应式 |
| `scripts/download-phoneme-audio.mjs` | 从公开仓库下载 46 个音标录音 |
| `scripts/build-phoneme-index.mjs` | 离线切音并生成 `public/atlas/phonemes/index.json` |
| `scripts/audit-phonemes.mts` | 扫描词库全部音标，确认每个符号都有录音或兜底 |
| `public/atlas/phonemes/` | 46 个 `<音标>_isolation.mp3` + `index.json` |
| `changes.patch` | 相对上游版本的 unified diff（不含二进制音频） |

## 应用方式

1. 把 `src/`、`scripts/`、`public/atlas/phonemes/` 按相同路径复制进上游 `word-atlas-main`。
2. 或者从仓库根目录应用文本补丁：

```bash
git apply -p1 changes.patch
```

`changes.patch` 不含 mp3，音标库目录需要单独复制。

如果已有本地改动，建议手动合并：

1. 复制 `src/lib/syllable.ts`、`src/lib/syllable.test.ts`、`src/lib/syllable-sound.ts`、`src/lib/audio-slice.ts`、`src/lib/audio-slice.test.ts`、`src/ui/SyllableLab.tsx`、`src/ui/syllablePalette.ts`、`src/store/session.test.ts`
2. 合并 `src/lib/audio.ts` 里的 `playAudioRange`
3. 合并 `src/store/store.ts` 的 `QuizKind` / `Step` 类型，`src/store/session.ts` 的 `buildPuzzle` 和新词步骤
4. 合并 `src/pages/Learn.tsx` 的 `BuildPrompt` / `BuildExercise`
5. 按上面的接入位置改 `EntryView.tsx`
6. 从 `app.css` 里取 `.entry-visual`、`.sl-*`、`.build-*`、`.entry-intro .sl-*` 和 `@media (min-width: 760px)` 里的 `.intro .learn-actions::before` 规则
7. 复制 `public/atlas/phonemes/`，否则音节会回退到设备语音

## 验证

```bash
npm test        # 32 个测试全部通过
npm run build   # tsc -b && vite build 通过
npx tsx scripts/audit-phonemes.mts   # 53 个音标符号全部有录音或兜底
```

## 说明

- 新词不再额外做一道识别题：拼词题自带插画/例句提示，就是该词的首次作答；复习词仍按原逻辑轮换 meaning / picture / listen / spell，高稳定度卡片偶尔会出现拼词。
- 干扰块来自同首字母、长度相近的词，数量由词长和音节数决定（4 / 6 / 8 块）。
- 拆分是学习用的规则推断，不是词典发音标注；专有名词、外来词、缩减发音可能和词典略有出入。
- 面板逐拍读的是音素拼接，天然比整词录音更“断”，适合拼读练习；最后一步始终回到整词真人录音。
- 词条没有音标或音标符号不在库中时，该拍回退到设备语音，并对弱读后缀做重拼写。
- 音频版权：代码/界面沿用上游 MIT；词库数据与插画 CC BY 4.0；音标录音来自第三方公开仓库并注明牛津来源。若要商用或再分发，请先确认该音频的使用许可，必要时替换为你拥有授权的录音。
