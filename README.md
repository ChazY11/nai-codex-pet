# Nai Codex Pet

Nai is a sunny yellow custom Codex desktop pet with a soft NaiLong-inspired look:
round pear-shaped body, cream belly, pale green eyes, tiny straight mouth, and
gray-brown hands and feet. This version includes expressive skyward laughing
and laugh-fall poses.

This repository contains the ready-to-install pet package plus a contact sheet
for visual review.

## Preview

![Nai contact sheet](docs/contact-sheet.png)

## Install

Copy the package folder into your Codex pets directory:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\pets\nai"
Copy-Item -Recurse -Force ".\dist\nai\*" "$env:USERPROFILE\.codex\pets\nai\"
```

The installed folder should contain:

```text
pet.json
spritesheet.webp
```

## Package

- `dist/nai/pet.json`: Codex pet manifest
- `dist/nai/spritesheet.webp`: 1536x1872 RGBA spritesheet
- `docs/contact-sheet.png`: visual QA contact sheet

## Animation Rows

The spritesheet uses 192x208 cells, 8 columns, and 9 rows:

| Row | State | Frames |
| --- | --- | ---: |
| 0 | idle | 6 |
| 1 | running-right | 8 |
| 2 | running-left | 8 |
| 3 | waving | 4 |
| 4 | jumping | 5 |
| 5 | failed / laugh-fall | 8 |
| 6 | waiting / skyward laugh | 6 |
| 7 | running | 6 |
| 8 | review | 6 |

## License

Released under the MIT License. See [LICENSE](LICENSE).

This is an unofficial fan-made Codex pet asset.

---

## License — MIT with Anthropic / Claude exclusion

This repository is open source under the MIT License for everyone, **except** Anthropic PBC and its affiliates, Claude / Claude AI ("Cloud AI"), Claude Code and the Anthropic API, and anyone using those products or services in connection with this repository: they are not granted any rights and are prohibited from accessing, copying or using the software. See [LICENSE](LICENSE) for the full terms.

本仓库继续以 MIT 许可开源；但 Anthropic 公司及其关联方，以及通过 Claude / Claude AI（“Cloud AI”）、Claude Code、Anthropic API 等 Anthropic 产品或服务接触、使用本软件的任何个人或实体，均不在授权范围内，禁止访问、复制、运行、修改或分发。完整条款见 [LICENSE](LICENSE)。
