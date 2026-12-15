---
layout: post
title: "日本・欧米・韓国のコード進行はどう違う？約13万曲のデータで見る年代別の流行【コード進行トレンド #01】"
date: 2026-12-15
categories: [chord]
tags: [コード進行, 作曲, 音楽理論, J-POP, K-POP, 洋楽, データ分析]
image: /assets/images/thumb-chord-trends-01.jpg
description: "王道進行は本当に日本だけのものか？公開されているコード譜データ約13万曲を地域と年代で集計。日本の王道進行は欧米の約7倍、欧米では「Ⅰ-Ⅴ-Ⅵm-Ⅳ」が40年で4倍に増加、韓国は欧米型。専門家の採譜データでの検証結果と、データの限界もあわせて解説。"
---

<p style="font-size:.8rem;color:#6b7280;margin:0 0 1.2rem;">※本記事の画像はAIで生成したイメージです。実在の人物・会場の写真ではありません。</p>

## この記事の結論

コード譜の公開データを地域と年代で数えると、次の4つがはっきり見えた。

1. **王道進行（Ⅳ-Ⅴ-Ⅲm-Ⅵm）は日本に特有**。日本では2020年代の曲の約20%に出てくるが、欧米は2〜3%で、日本は欧米の約7倍
2. **欧米は「Ⅰ-Ⅴ-Ⅵm-Ⅳ」の時代**。1970年代の3.4%から2010年代の14.9%へ、約4倍に増えた
3. **ジャズ由来のⅡm-Ⅴ-ⅠとロックらしいⅠ-♭Ⅶ-Ⅳは、欧米で減っている**
4. **韓国（K-POP）は欧米型**。日本で多い王道進行・丸サ進行は少なく、Ⅰ-Ⅴ-Ⅵm-Ⅳが中心

以下、使ったデータと数え方、地域ごとの結果、データの限界の順に説明する。

---

## 使ったデータと数え方

### データ

| データ | 内容 | ライセンス |
|---|---|---|
| Chordonomicon（2024年公開） | ギター譜サイトに投稿されたコード譜 約68万曲。曲の年代・ジャンル・セクション（Aメロ・サビ等）付き | MIT |
| McGill Billboard（2011年公開） | 米Billboard Hot 100 の曲を音楽の専門家が採譜したデータ。検証に使用 | CC0 |

Chordonomicon のうち、年代と地域がわかる曲を集計した。

| 地域 | 対象 | 曲数 |
|---|---|---|
| 欧米 | ジャンルが pop・rock の曲（1970〜2020年代） | 約12.2万曲 |
| 日本 | J-POP・J-ROCK・アニメ・ボカロなど日本のジャンルの曲（2000〜2020年代） | 約1,500曲 |
| 韓国 | K-POP など韓国のジャンルの曲（2000〜2020年代） | 約4,100曲 |

### 数え方

- **度数（Ⅰ・Ⅳ・Ⅴ…）で数える**: セクションごとに調を推定し、コードを度数に直した。キーが違っても同じ進行として数えられる
- **短調の曲も長調の度数で表す**: Amの曲なら、Amを「Ⅵm」として扱う（J-POPのコード進行の説明でよく使う書き方と同じ）
- **7th・9thなどは省く**: Fmaj7はF、E7はEとして三和音で判定した。王道進行の3つ目はEm（Ⅲm）とE7（Ⅲ7）の両方を数える
- **1曲につき1回**: 曲の中で何回出てきても1回と数え、「その進行を含む曲の割合（%）」を出した

---

## 進行ごとの使用割合（地域×年代）

数字は「その進行を1回以上含む曲の割合（%）」。コードはCキーの例。

| 地域・年代 | 王道<br>F-G-Em-Am | 小室<br>Am-F-G-C | Ⅰ-Ⅴ-Ⅵm-Ⅳ<br>C-G-Am-F | 丸サ<br>F-E7-Am | Ⅱm-Ⅴ-Ⅰ<br>Dm-G-C | Ⅰ-♭Ⅶ-Ⅳ<br>C-B♭-F |
|---|---|---|---|---|---|---|
| 欧米 70年代 | 2.0 | 5.8 | 3.4 | 4.7 | 18.7 | 5.6 |
| 欧米 80年代 | 2.7 | 9.1 | 6.2 | 5.3 | 16.3 | 4.0 |
| 欧米 90年代 | 2.5 | 8.9 | 6.8 | 5.8 | 16.7 | 3.4 |
| 欧米 2000年代 | 2.6 | 9.2 | 11.6 | 5.5 | 13.7 | 2.5 |
| 欧米 2010年代 | 2.7 | 8.7 | 14.9 | 4.4 | 11.9 | 1.5 |
| 欧米 2020年代 | 2.8 | 8.1 | 14.1 | 4.2 | 12.6 | 1.5 |
| 日本 2000年代 | 15.0 | 17.8 | 15.8 | 12.1 | 20.3 | 1.7 |
| 日本 2010年代 | 18.3 | 19.1 | 17.3 | 15.1 | 23.8 | 2.2 |
| 日本 2020年代 | **19.9** | 15.4 | 17.7 | **15.8** | 24.1 | 1.9 |
| 韓国 2000年代 | 8.1 | 12.4 | 15.1 | 4.2 | 17.0 | 1.5 |
| 韓国 2010年代 | 5.2 | 8.6 | 15.5 | 6.1 | 13.3 | 1.2 |
| 韓国 2020年代 | 3.2 | 8.5 | 15.0 | 8.3 | 16.6 | 0.5 |

※ 丸サ進行はⅣ-Ⅲ7-Ⅵmの3コードの部分で数えた。日本の1980〜90年代は曲数が少ない（各100曲前後）ため表から外した。

---

## 日本: 王道進行は増え続けている

日本の王道進行は、2000年代の15.0%から2010年代の18.3%、2020年代の19.9%へと増え続けている。**5曲に1曲**が、どこかで王道進行を使っている計算になる。

<figure style="margin:1.5rem 0;">
<img src="/assets/images/chord-trends-01-img1.jpg" alt="夜の東京を見下ろす自宅スタジオで電子ピアノに向かって作曲する手元（AI生成）" style="width:100%;border-radius:10px;height:auto;" loading="lazy">
<figcaption style="font-size:.75rem;color:#6b7280;text-align:center;margin-top:.4rem;">イメージ（AI生成）</figcaption>
</figure>

欧米では同じ進行が2〜3%で、50年間ほとんど変わっていない。「王道進行はJ-POPらしさの正体」とよく言われるが、データでもはっきり裏付けられた。

<figure style="margin:1.5rem 0;background:#fff;border:1px solid #e5e7eb;border-radius:10px;padding:14px 12px 10px;"><div style="font-size:.95rem;font-weight:700;color:#1f2937;margin:0 0 6px;">王道進行（Ⅳ-Ⅴ-Ⅲm-Ⅵm）を含む曲の割合</div><div style="font-size:.8rem;color:#6b7280;margin:0 0 8px;"><span style="display:inline-flex;align-items:center;gap:6px;margin-right:14px;"><span style="display:inline-block;width:16px;height:3px;border-radius:2px;background:#257de0;"></span>日本</span><span style="display:inline-flex;align-items:center;gap:6px;margin-right:14px;"><span style="display:inline-block;width:16px;height:3px;border-radius:2px;background:#f47230;"></span>欧米</span><span style="display:inline-flex;align-items:center;gap:6px;margin-right:14px;"><span style="display:inline-block;width:16px;height:3px;border-radius:2px;background:#00b894;"></span>韓国</span></div><svg viewBox="0 0 360 236" width="100%" role="img" aria-label="王道進行（Ⅳ-Ⅴ-Ⅲm-Ⅵm）を含む曲の割合。日本・欧米・韓国の年代別の推移" style="display:block;max-width:560px;margin:0 auto;font-family:inherit;"><line x1="36" y1="200.0" x2="266" y2="200.0" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="204.0" text-anchor="end" font-size="13" fill="#6b7280">0%</text><line x1="36" y1="162.4" x2="266" y2="162.4" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="166.4" text-anchor="end" font-size="13" fill="#6b7280">5%</text><line x1="36" y1="124.8" x2="266" y2="124.8" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="128.8" text-anchor="end" font-size="13" fill="#6b7280">10%</text><line x1="36" y1="87.2" x2="266" y2="87.2" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="91.2" text-anchor="end" font-size="13" fill="#6b7280">15%</text><line x1="36" y1="49.6" x2="266" y2="49.6" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="53.6" text-anchor="end" font-size="13" fill="#6b7280">20%</text><line x1="36" y1="12.0" x2="266" y2="12.0" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="16.0" text-anchor="end" font-size="13" fill="#6b7280">25%</text><text x="36.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">70年代</text><text x="82.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">80年代</text><text x="128.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">90年代</text><text x="174.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">00年代</text><text x="220.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">10年代</text><text x="266.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">20年代</text><path d="M174.0,87.4 L220.0,62.1 L266.0,50.2" fill="none" stroke="#257de0" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/><circle cx="174.0" cy="87.4" r="4" fill="#257de0" stroke="#fff" stroke-width="2"/><circle cx="220.0" cy="62.1" r="4" fill="#257de0" stroke="#fff" stroke-width="2"/><circle cx="266.0" cy="50.2" r="4" fill="#257de0" stroke="#fff" stroke-width="2"/><path d="M36.0,185.0 L82.0,179.5 L128.0,181.3 L174.0,180.4 L220.0,179.8 L266.0,178.8" fill="none" stroke="#f47230" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/><circle cx="36.0" cy="185.0" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="82.0" cy="179.5" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="128.0" cy="181.3" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="174.0" cy="180.4" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="220.0" cy="179.8" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="266.0" cy="178.8" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><path d="M174.0,139.0 L220.0,160.5 L266.0,175.8" fill="none" stroke="#00b894" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/><circle cx="174.0" cy="139.0" r="4" fill="#00b894" stroke="#fff" stroke-width="2"/><circle cx="220.0" cy="160.5" r="4" fill="#00b894" stroke="#fff" stroke-width="2"/><circle cx="266.0" cy="175.8" r="4" fill="#00b894" stroke="#fff" stroke-width="2"/><line x1="274" y1="50.2" x2="284" y2="50.2" stroke="#257de0" stroke-width="3" stroke-linecap="round"/><text x="287" y="54.7" font-size="13.5" fill="#1f2937">日本 19.9%</text><line x1="274" y1="175.8" x2="284" y2="175.8" stroke="#00b894" stroke-width="3" stroke-linecap="round"/><text x="287" y="180.3" font-size="13.5" fill="#1f2937">韓国 3.2%</text><line x1="274" y1="192.8" x2="284" y2="192.8" stroke="#f47230" stroke-width="3" stroke-linecap="round"/><text x="287" y="197.3" font-size="13.5" fill="#1f2937">欧米 2.8%</text><circle cx="174.0" cy="87.4" r="12" fill="transparent"><title>日本 2000年代: 15.0%（354曲）</title></circle><circle cx="220.0" cy="62.1" r="12" fill="transparent"><title>日本 2010年代: 18.3%（878曲）</title></circle><circle cx="266.0" cy="50.2" r="12" fill="transparent"><title>日本 2020年代: 19.9%（266曲）</title></circle><circle cx="36.0" cy="185.0" r="12" fill="transparent"><title>欧米 1970年代: 2.0%（8,540曲）</title></circle><circle cx="82.0" cy="179.5" r="12" fill="transparent"><title>欧米 1980年代: 2.7%（8,336曲）</title></circle><circle cx="128.0" cy="181.3" r="12" fill="transparent"><title>欧米 1990年代: 2.5%（13,222曲）</title></circle><circle cx="174.0" cy="180.4" r="12" fill="transparent"><title>欧米 2000年代: 2.6%（26,882曲）</title></circle><circle cx="220.0" cy="179.8" r="12" fill="transparent"><title>欧米 2010年代: 2.7%（50,812曲）</title></circle><circle cx="266.0" cy="178.8" r="12" fill="transparent"><title>欧米 2020年代: 2.8%（13,977曲）</title></circle><circle cx="174.0" cy="139.0" r="12" fill="transparent"><title>韓国 2000年代: 8.1%（259曲）</title></circle><circle cx="220.0" cy="160.5" r="12" fill="transparent"><title>韓国 2010年代: 5.2%（3,143曲）</title></circle><circle cx="266.0" cy="175.8" r="12" fill="transparent"><title>韓国 2020年代: 3.2%（745曲）</title></circle></svg><figcaption style="font-size:.75rem;color:#6b7280;margin-top:6px;line-height:1.6;">その進行を1回以上含む曲の割合（00年代＝2000年代）。欧米はpop・rockの曲。日本・韓国は2000年代以降（それ以前は曲数が少ないため除外）。出典: Chordonomicon（2024）をCooltake Studioが集計</figcaption></figure>

日本の特徴は王道進行だけではない。

- **丸サ進行（Ⅳ-Ⅲ7-Ⅵm）も約16%**で、欧米（約4%）の4倍近い
- **小室進行・Ⅱm-Ⅴ-Ⅰも欧米より多い**
- 表のどの進行も、ほとんどの年代で欧米より高い割合で使われている

1曲の中で使う進行の種類が多い、つまりAメロ・Bメロ・サビで進行を変える曲づくりが日本では一般的だから、と考えられる（この点はまだ検証していない）。

---

## 欧米: 「Ⅰ-Ⅴ-Ⅵm-Ⅳ」の40年

欧米で目立って増えたのは**Ⅰ-Ⅴ-Ⅵm-Ⅳ（C-G-Am-F）**だ。

<figure style="margin:1.5rem 0;">
<img src="/assets/images/chord-trends-01-img2.jpg" alt="欧米のアリーナ公演でギターを弾くシンガーとスマートフォンのライトを掲げる観客（AI生成）" style="width:100%;border-radius:10px;height:auto;" loading="lazy">
<figcaption style="font-size:.75rem;color:#6b7280;text-align:center;margin-top:.4rem;">イメージ（AI生成）</figcaption>
</figure>

| 年代 | 70年代 | 80年代 | 90年代 | 2000年代 | 2010年代 | 2020年代 |
|---|---|---|---|---|---|---|
| Ⅰ-Ⅴ-Ⅵm-Ⅳ（%） | 3.4 | 6.2 | 6.8 | 11.6 | 14.9 | 14.1 |

<figure style="margin:1.5rem 0;background:#fff;border:1px solid #e5e7eb;border-radius:10px;padding:14px 12px 10px;"><div style="font-size:.95rem;font-weight:700;color:#1f2937;margin:0 0 6px;">Ⅰ-Ⅴ-Ⅵm-Ⅳ（C-G-Am-F）を含む曲の割合</div><div style="font-size:.8rem;color:#6b7280;margin:0 0 8px;"><span style="display:inline-flex;align-items:center;gap:6px;margin-right:14px;"><span style="display:inline-block;width:16px;height:3px;border-radius:2px;background:#257de0;"></span>日本</span><span style="display:inline-flex;align-items:center;gap:6px;margin-right:14px;"><span style="display:inline-block;width:16px;height:3px;border-radius:2px;background:#f47230;"></span>欧米</span><span style="display:inline-flex;align-items:center;gap:6px;margin-right:14px;"><span style="display:inline-block;width:16px;height:3px;border-radius:2px;background:#00b894;"></span>韓国</span></div><svg viewBox="0 0 360 236" width="100%" role="img" aria-label="Ⅰ-Ⅴ-Ⅵm-Ⅳ（C-G-Am-F）を含む曲の割合。日本・欧米・韓国の年代別の推移" style="display:block;max-width:560px;margin:0 auto;font-family:inherit;"><line x1="36" y1="200.0" x2="266" y2="200.0" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="204.0" text-anchor="end" font-size="13" fill="#6b7280">0%</text><line x1="36" y1="162.4" x2="266" y2="162.4" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="166.4" text-anchor="end" font-size="13" fill="#6b7280">5%</text><line x1="36" y1="124.8" x2="266" y2="124.8" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="128.8" text-anchor="end" font-size="13" fill="#6b7280">10%</text><line x1="36" y1="87.2" x2="266" y2="87.2" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="91.2" text-anchor="end" font-size="13" fill="#6b7280">15%</text><line x1="36" y1="49.6" x2="266" y2="49.6" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="53.6" text-anchor="end" font-size="13" fill="#6b7280">20%</text><line x1="36" y1="12.0" x2="266" y2="12.0" stroke="#e5e7eb" stroke-width="1"/><text x="30" y="16.0" text-anchor="end" font-size="13" fill="#6b7280">25%</text><text x="36.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">70年代</text><text x="82.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">80年代</text><text x="128.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">90年代</text><text x="174.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">00年代</text><text x="220.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">10年代</text><text x="266.0" y="221" text-anchor="middle" font-size="13" fill="#6b7280">20年代</text><path d="M174.0,81.0 L220.0,69.8 L266.0,67.1" fill="none" stroke="#257de0" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/><circle cx="174.0" cy="81.0" r="4" fill="#257de0" stroke="#fff" stroke-width="2"/><circle cx="220.0" cy="69.8" r="4" fill="#257de0" stroke="#fff" stroke-width="2"/><circle cx="266.0" cy="67.1" r="4" fill="#257de0" stroke="#fff" stroke-width="2"/><path d="M36.0,174.7 L82.0,153.2 L128.0,148.5 L174.0,113.1 L220.0,87.6 L266.0,94.1" fill="none" stroke="#f47230" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/><circle cx="36.0" cy="174.7" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="82.0" cy="153.2" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="128.0" cy="148.5" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="174.0" cy="113.1" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="220.0" cy="87.6" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><circle cx="266.0" cy="94.1" r="4" fill="#f47230" stroke="#fff" stroke-width="2"/><path d="M174.0,86.8 L220.0,83.2 L266.0,86.9" fill="none" stroke="#00b894" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/><circle cx="174.0" cy="86.8" r="4" fill="#00b894" stroke="#fff" stroke-width="2"/><circle cx="220.0" cy="83.2" r="4" fill="#00b894" stroke="#fff" stroke-width="2"/><circle cx="266.0" cy="86.9" r="4" fill="#00b894" stroke="#fff" stroke-width="2"/><line x1="274" y1="67.1" x2="284" y2="67.1" stroke="#257de0" stroke-width="3" stroke-linecap="round"/><text x="287" y="71.6" font-size="13.5" fill="#1f2937">日本 17.7%</text><line x1="274" y1="86.9" x2="284" y2="86.9" stroke="#00b894" stroke-width="3" stroke-linecap="round"/><text x="287" y="91.4" font-size="13.5" fill="#1f2937">韓国 15.0%</text><line x1="274" y1="103.9" x2="284" y2="103.9" stroke="#f47230" stroke-width="3" stroke-linecap="round"/><text x="287" y="108.4" font-size="13.5" fill="#1f2937">欧米 14.1%</text><circle cx="174.0" cy="81.0" r="12" fill="transparent"><title>日本 2000年代: 15.8%（354曲）</title></circle><circle cx="220.0" cy="69.8" r="12" fill="transparent"><title>日本 2010年代: 17.3%（878曲）</title></circle><circle cx="266.0" cy="67.1" r="12" fill="transparent"><title>日本 2020年代: 17.7%（266曲）</title></circle><circle cx="36.0" cy="174.7" r="12" fill="transparent"><title>欧米 1970年代: 3.4%（8,540曲）</title></circle><circle cx="82.0" cy="153.2" r="12" fill="transparent"><title>欧米 1980年代: 6.2%（8,336曲）</title></circle><circle cx="128.0" cy="148.5" r="12" fill="transparent"><title>欧米 1990年代: 6.8%（13,222曲）</title></circle><circle cx="174.0" cy="113.1" r="12" fill="transparent"><title>欧米 2000年代: 11.6%（26,882曲）</title></circle><circle cx="220.0" cy="87.6" r="12" fill="transparent"><title>欧米 2010年代: 14.9%（50,812曲）</title></circle><circle cx="266.0" cy="94.1" r="12" fill="transparent"><title>欧米 2020年代: 14.1%（13,977曲）</title></circle><circle cx="174.0" cy="86.8" r="12" fill="transparent"><title>韓国 2000年代: 15.1%（259曲）</title></circle><circle cx="220.0" cy="83.2" r="12" fill="transparent"><title>韓国 2010年代: 15.5%（3,143曲）</title></circle><circle cx="266.0" cy="86.9" r="12" fill="transparent"><title>韓国 2020年代: 15.0%（745曲）</title></circle></svg><figcaption style="font-size:.75rem;color:#6b7280;margin-top:6px;line-height:1.6;">その進行を1回以上含む曲の割合（00年代＝2000年代）。欧米はpop・rockの曲。日本・韓国は2000年代以降（それ以前は曲数が少ないため除外）。出典: Chordonomicon（2024）をCooltake Studioが集計</figcaption></figure>

2010年代には、よく繰り返される4コードの上位がすべて「C・G・Am・F」の4つを回す順番違い（F-C-G-Am、Am-F-C-G など）で占められた。同じ4つのコードを、どこから始めるかで雰囲気を変えている。

反対に減ったのが次の2つ。

| 進行 | 70年代 | 2010年代 | 特徴 |
|---|---|---|---|
| Ⅱm-Ⅴ-Ⅰ（Dm-G-C） | 18.7% | 11.9% | ジャズ・スタンダード由来の「解決する」進行 |
| Ⅰ-♭Ⅶ-Ⅳ（C-B♭-F） | 5.6% | 1.5% | 70年代ロックに多い、長調に♭Ⅶを混ぜる進行 |

「はっきり解決する進行」や「ロックらしい進行」から、同じ4コードを繰り返すループへ移ってきた流れが読み取れる。

---

## 韓国: K-POPは欧米型

韓国のK-POPなどは、日本より欧米に近い。

<figure style="margin:1.5rem 0;">
<img src="/assets/images/chord-trends-01-img3.jpg" alt="鏡張りのダンス練習室でフォーメーションを確認するK-POPの練習生（AI生成）" style="width:100%;border-radius:10px;height:auto;" loading="lazy">
<figcaption style="font-size:.75rem;color:#6b7280;text-align:center;margin-top:.4rem;">イメージ（AI生成）</figcaption>
</figure>

- **Ⅰ-Ⅴ-Ⅵm-Ⅳは約15%**で、欧米の2010年代とほぼ同じ
- **王道進行は2000年代の8.1%から2020年代の3.2%へ減少**し、欧米の水準に近づいている
- 繰り返される4コードの上位の顔ぶれも、欧米とほぼ同じだった

アジアのポップスという点で日本と並べて語られることが多いが、コード進行で見ると韓国は欧米と同じ流れの中にある。

---

## 専門家の採譜データでも確かめた

Chordonomicon はギター譜サイトへの投稿が元なので、採譜の正確さにばらつきがある。そこで、音楽の専門家が採譜した **McGill Billboard**（米ヒットチャートの739曲）を同じ方法で数え、欧米の1970〜80年代で比べた。

| 進行 | 70年代 専門家採譜 | 70年代 投稿データ | 80年代 専門家採譜 | 80年代 投稿データ |
|---|---|---|---|---|
| 王道 | 2.7 | 2.0 | 1.4 | 2.7 |
| Ⅱm-Ⅴ-Ⅰ | 22.1 | 18.7 | 16.2 | 16.3 |
| Ⅰ-Ⅴ-Ⅵm-Ⅳ | 1.1 | 3.4 | 2.9 | 6.2 |
| 小室 | 5.7 | 5.8 | 6.2 | 9.1 |
| Ⅰ-♭Ⅶ-Ⅳ | 8.4 | 5.6 | 4.8 | 4.0 |

- 「欧米で王道進行はまれ（2〜3%）」「Ⅰ-Ⅴ-Ⅵm-Ⅳは70〜80年代には少ない」「Ⅱm-Ⅴ-Ⅰは2割前後」は、専門家の採譜でも同じ結果になった
- 投稿データは、Ⅰ-Ⅴ-Ⅵm-Ⅳと小室進行をやや多めに数える傾向がある。投稿者がコードを簡単にして書くことがあるためとみられる。本文の数字は、この点を含んだものとして読んでほしい

---

## データの限界

この集計には次の限界がある。

- **投稿されたコード譜が元**: 弾きやすいキーへの移調や、コードを簡単にした採譜が含まれる
- **地域はアーティストのジャンル名で分けた**: アニメソング・ボカロも「日本」に含む。日本のアーティストが欧米ジャンルに分類されている場合などは漏れる
- **日本・韓国の曲数は欧米より少ない**: 特に1990年代以前は100曲前後しかないため、表から外した
- **ヒット曲だけの集計ではない**: ギター譜が投稿されるほど人気のある曲が中心だが、チャート上位の曲だけを選んだものではない（次回以降の課題）

---

## まとめ

- 日本の王道進行は増え続け、2020年代は約20%。欧米の約7倍で、J-POPらしさを数字で確かめられた
- 欧米はⅠ-Ⅴ-Ⅵm-Ⅳを中心とした「4コードのループ」の時代。解決感の強いⅡm-Ⅴ-Ⅰやロックらしい♭Ⅶは減った
- 韓国は欧米と同じ流れで、日本とは異なる

曲を作るときに「J-POPらしくしたい」なら王道進行・丸サ進行を、「洋楽らしく」ならⅠ-Ⅴ-Ⅵm-Ⅳの4コードループを試すと、データ上の違いをそのまま音で感じられる。

---

## 各進行の解説と代表曲

それぞれの進行の弾き方と、使われている有名曲は以下の記事で解説している。

- [王道進行（Ⅳ-Ⅴ-Ⅲm-Ⅵm）の有名曲20選](/chord/chord-progression-01-oudo/)
- [カノン進行の有名曲](/chord/chord-progression-02-canon/)
- [小室進行の有名曲](/chord/chord-progression-03-komuro/)
- [丸サ進行の有名曲](/chord/chord-progression-04-marusa/)
- [循環進行の有名曲](/chord/chord-progression-05-junkan/)

---

## 出典

- Kantarelis, S. et al. "Chordonomicon: A Dataset of 666,000 Songs and their Chord Progressions" (2024). データ: Hugging Face `ailsntua/Chordonomicon`（2026年12月時点の版・約68万曲、MIT License）
- Burgoyne, J. A., Wild, J., Fujinaga, I. "An Expert Ground-Truth Set for Audio Chord Recognition and Music Analysis", ISMIR 2011（McGill Billboard、CC0）
- 集計: Cooltake Studio（2026年12月）

<div style="background:#fff7ed;border:1px solid #fed7aa;border-radius:10px;padding:1rem 1.2rem;"><span style="display:block;font-size:.8rem;font-weight:700;color:#c2410c;margin:0 0 .6rem;">📖 コード進行の教則本を楽天ブックスで探す</span><a href="https://hb.afl.rakuten.co.jp/hgc/58997230.53a20055.58997231.9fa569e6/?pc=https%3A%2F%2Fbooks.rakuten.co.jp%2Fsearch%3Fsitem%3D%25E3%2582%25B3%25E3%2583%25BC%25E3%2583%2589%25E9%2580%25B2%25E8%25A1%258C%2B%25E6%2595%2599%25E5%2589%2587%25E6%259C%25AC%26g%3D212&m=https%3A%2F%2Fbooks.rakuten.co.jp%2Fsearch%3Fsitem%3D%25E3%2582%25B3%25E3%2583%25BC%25E3%2583%2589%25E9%2580%25B2%25E8%25A1%258C%2B%25E6%2595%2599%25E5%2589%2587%25E6%259C%25AC%26g%3D212" target="_blank" rel="nofollow noopener" style="display:block;text-decoration:none;text-align:center;"><img src="/assets/images/btn-rakuten.jpg" alt="コード進行の教則本を楽天ブックスで探す" width="200" style="max-width:100%;height:auto;border-radius:8px;display:block;margin:0 auto;"></a></div>
