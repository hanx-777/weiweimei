<div align="center">
  <h1>weiweimei · 维什戴尔·维维美 Codex 桌面宠物</h1>
  <p>Uniform-scale Lanczos rebuilt Codex v2 animated desktop pet asset pack (9 actions · 16 directions · 8×11 grid)</p>
  <img src="https://img.shields.io/badge/Codex_Pet-v2-8250df?style=flat-square" alt="Codex v2" />
  <img src="https://img.shields.io/badge/Spritesheet-1536×2288_WebP-0969da?style=flat-square" alt="Spritesheet" />
  <img src="https://img.shields.io/badge/Actions-9_×_16_Directions-1a7f37?style=flat-square" alt="9 Actions x 16 Directions" />
</div>

<br />

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./preview-look-directions.png" alt="16 Directions Preview" width="100%" /><br />
      <sub><b>16 个朝向预览</b> (`preview-look-directions.png`)</sub>
    </td>
    <td width="50%" align="center">
      <img src="./preview-contact-sheet.png" alt="Contact Sheet Overview" width="100%" /><br />
      <sub><b>动作与朝向总览</b> (`preview-contact-sheet.png`)</sub>
    </td>
  </tr>
</table>

## 中文说明

这是 Codex v2 animated pet 包，保留 `weiweimei` ID、9 个标准动作、16 个朝向和 8×11 图集接口。

本版从仓库原始 GIF 重新提取，不在旧图集上继续放大。以 `relax.gif` 的主体高度作为统一尺度，所有动作共用同一缩放基准、水平中心和脚底锚点；重采样采用透明度感知的 Lanczos，并做轻度锐化以减少边缘发软。

## English Summary

A unified-scale **Codex v2** animated desktop pet sprite pack (`weiweimei`), rebuilt from source GIF frames using alpha-aware Lanczos resampling and consistent bottom-anchor alignment across **9 standard actions** and **16 look directions** on an **8×11 sprite grid**.

## 文件清单 · Files

- `pet.json`：Codex v2 宠物元数据
- `spritesheet.webp`：无损 RGBA 主图集，`1536×2288`
- `spritesheet.png`：PNG 备份
- `preview-contact-sheet.png`：动作与朝向总览
- `preview-look-directions.png`：16 个朝向预览
- `registration-manifest.json`：统一尺寸、缩放和基线记录
- `validation.json`：Codex v2 图集验证结果

## 素材来源 · Attribution

动作和角色素材主要来自 [OTAXIO/digit_maid 的维什戴尔皮肤素材](https://github.com/OTAXIO/digit_maid/tree/main/resource/wisdel/%E7%9A%AE%E8%82%A4%E7%B4%A0%E6%9D%90)。
