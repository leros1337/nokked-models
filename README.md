# nokked-models

The speech models that [Nokked](https://nokked.neechan.pro), a dictation keyboard for iPhone and iPad, downloads on request.
They are other people's work, kept here unchanged so that the app has one place to get them from. There is no code here.

The files are in the [releases](../../releases). Each release stays as it is, because versions of the app ask for it by name;
new or changed models come as a new release. [SHA256SUMS](SHA256SUMS) lists the checksum of every file in `v1`:

```sh
shasum -a 256 -c SHA256SUMS
```

## TinyASR

One model for each language or group of related languages, from [TinyASR](https://github.com/dkaraush/tinyasr), revision
[`c2e03f26`](https://github.com/dkaraush/tinyasr/tree/c2e03f26442ab2e4b9e14c3919a85eede2f86d84/models), under the
[Apache License 2.0](LICENSES/TinyASR-Apache-2.0.txt). According to its author, the models were trained primarily on
[YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (ESPnet, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)),
and the Uzbek one together with [kotib.ai](https://kotib.ai/).

| File | Languages Nokked uses it for | Size |
|---|---|---|
| `am.tzf.gz` | am-ET | 36.7 MB |
| `ar.tzf.gz` | ar-SA | 31.3 MB |
| `be.tzf.gz` | be-BY | 36.8 MB |
| `bg-sr-hr-bs-sl-mk.tzf.gz` | bg-BG, sr-Cyrl-RS, sr-Latn-RS, hr-HR, bs-BA, sl-SI, mk-MK | 36.8 MB |
| `bn.tzf.gz` | bn-BD | 35.8 MB |
| `el.tzf.gz` | el-GR | 35.8 MB |
| `en-es-it-pt.tzf.gz` | es-ES, it-IT, pt-BR | 32.2 MB |
| `en-km.tzf.gz` | km-KH | 30.1 MB |
| `fa.tzf.gz` | fa-IR | 35.8 MB |
| `fr-de.tzf.gz` | fr-FR, de-DE | 32.3 MB |
| `gu-bn-pa-si-or-as.tzf.gz` | gu-IN, pa-IN, si-LK, or-IN, as-IN | 38.3 MB |
| `he.tzf.gz` | he-IL | 37.8 MB |
| `hi-mr-ur.tzf.gz` | hi-IN, mr-IN, ur-PK | 31.8 MB |
| `hu-fi-et.tzf.gz` | hu-HU, fi-FI, et-EE | 37.8 MB |
| `id-ms.tzf.gz` | id-ID, ms-MY | 31.3 MB |
| `ja.tzf.gz` | ja-JP | 38.8 MB |
| `ka-hy.tzf.gz` | ka-GE, hy-AM | 36.8 MB |
| `kk-ky.tzf.gz` | kk-KZ, ky-KG | 37.8 MB |
| `ko.tzf.gz` | ko-KR | 37.8 MB |
| `ku.tzf.gz` | ku-TR, ckb-IQ | 36.8 MB |
| `lt-lv.tzf.gz` | lt-LT, lv-LV | 36.8 MB |
| `mn.tzf.gz` | mn-MN | 36.7 MB |
| `my.tzf.gz` | my-MM | 35.8 MB |
| `nl-sv-no-da-is-af.tzf.gz` | nl-NL, sv-SE, nb-NO, nn-NO, da-DK, is-IS, af-ZA | 38.3 MB |
| `pl-cs-sk.tzf.gz` | pl-PL, cs-CZ, sk-SK | 31.8 MB |
| `ro-sq.tzf.gz` | ro-RO, sq-AL | 36.8 MB |
| `ta-te-kn-ml.tzf.gz` | ta-IN, te-IN, kn-IN, ml-IN | 38.7 MB |
| `tg.tzf.gz` | tg-TJ | 36.7 MB |
| `th-lo.tzf.gz` | th-TH, lo-LA | 36.8 MB |
| `tk.tzf.gz` | tk-TM | 36.8 MB |
| `tr-az.tzf.gz` | tr-TR, az-AZ | 31.3 MB |
| `tt-ba.tzf.gz` | tt-RU, ba-RU | 37.8 MB |
| `uz.tzf.gz` | uz-Latn-UZ, uz-Cyrl-UZ | 34.2 MB |
| `vi.tzf.gz` | vi-VN | 36.8 MB |
| `yue.tzf.gz` | yue-HK | 39.7 MB |
| `zh.tzf.gz` | zh-CN, zh-TW | 37.2 MB |

## GigaAM v4

Russian and English speech with punctuation, for Core ML on iOS 18 and later, under the [MIT License](LICENSES/GigaAM-MIT.txt),
© 2024 GigaChat Team, © 2026 Giga:

- the model: [GigaAM v4](https://github.com/salute-developers/GigaAM);
- its Core ML export: [smkrv/gigaam-v4-e2e-rnnt-coreml](https://huggingface.co/smkrv/gigaam-v4-e2e-rnnt-coreml) by Sergey Makarov;
- the 6-bit version kept here: [denproz/gigaam-v4-e2e-rnnt-coreml-6bit](https://huggingface.co/denproz/gigaam-v4-e2e-rnnt-coreml-6bit),
  revision `a7ef88ffe7db1486fc2e36c8c15f4b3bea7b5776`.

These are only the files Nokked's own engine reads, not the complete Core ML package: take that from the address above. Release
files can't be in folders, so the names here have dashes where the original has slashes.

| File | Original path | Size |
|---|---|---|
| `gigaam-v4-GigaAMv4DecoderStep.mlmodelc-weights-weight.bin` | `GigaAMv4DecoderStep.mlmodelc/weights/weight.bin` | 4.6 MB |
| `gigaam-v4-GigaAMv4Encoder.mlmodelc-coremldata.bin` | `GigaAMv4Encoder.mlmodelc/coremldata.bin` | 0.4 KB |
| `gigaam-v4-GigaAMv4Encoder.mlmodelc-model.mil` | `GigaAMv4Encoder.mlmodelc/model.mil` | 5.5 MB |
| `gigaam-v4-GigaAMv4Encoder.mlmodelc-weights-weight.bin` | `GigaAMv4Encoder.mlmodelc/weights/weight.bin` | 180.1 MB |
| `gigaam-v4-GigaAMv4JointStep.mlmodelc-weights-weight.bin` | `GigaAMv4JointStep.mlmodelc/weights/weight.bin` | 2.7 MB |
| `gigaam-v4-tokens.json` | `tokens.json` | 9.0 KB |

## Not affiliated

Neither this repository nor Nokked is affiliated with or endorsed by the authors of these models. If you are one of them and
would like something changed here, please open an issue.
