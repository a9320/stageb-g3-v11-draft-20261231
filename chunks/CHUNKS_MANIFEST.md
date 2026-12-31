# CHUNKS_MANIFEST · givegpt.rar · base64 分块（8 块）

**目标文件**：`givegpt.rar`，44624 字节，SHA-256 `a88a1abd26e5ac1b3d2746f1b8a9b7b3470d424020b638f4d339b72a47ad2680`。
**拼法**：按 part01 → part08 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 59500 个字符的 base64 串；`base64.b64decode(...)` 后应为 44624 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `b5419ea9e47051c0c677a8fdad3d06e45f9b5fef09c101edc8dcac1a2c8c3eb7` | 6000 | `a578fb37dc247ac5fa31cd733ec80051bf3170e302af832330d496f112aeb71d` |
| `part02.txt` | 8000 | `1a17aeebc6b6547761915a3afd4b80d1db5250dc8368a6ec5d33754458174506` | 6000 | `1ad75ae9306f6821fa9315c8ad29a478f305bdf30bda893dc83dc402db4f43ef` |
| `part03.txt` | 8000 | `570019aad0e83951e08a306ba880a81b40602bad51b5f34d99ca120ace128215` | 6000 | `b6603fb5cf2e116dc1e4cd1da84031f0eaf0423e6a65f21c76da70ad5bf5684c` |
| `part04.txt` | 8000 | `cbf9bca7782b7f6cdebb3fb83d9c215ca3a45460f75bd0c7b5a777f2821ea2f0` | 6000 | `740a466376fe757408edd9f913cfdc7512eb329ee994fbd98a558188f665c7fd` |
| `part05.txt` | 8000 | `5c5213a6b46deda16594bf5a5666c63e10d30fc4cf4c30900cad543c9a56984b` | 6000 | `cf1b017682affb2a32c9c08d2fe5c35ff1142d82787ae83722414111fd0a035a` |
| `part06.txt` | 8000 | `4a7fb544fc1842ed145ef469406e0544557ccd4874a6c3ad84f2c729807dbf80` | 6000 | `f3178ff4680135bf3ff9a43be7ef3db88d001c1bf46d7ad158a7aec2487e3331` |
| `part07.txt` | 8000 | `be0143ee42c452aff58fc460a8bbf5b6368cb6f2a2c5e1c482c348bf724e4804` | 6000 | `bf129b240995700c614a3b109ba270acf905c44706df9c601c1f202a9e7b9b98` |
| `part08.txt` | 3500 | `8f627aae7b5da41a2039d77bd7857bd44e16d98e8b628aec81a5720f23e6642d` | 2624 | `e66678f4f81f1372dc90a813e443773e708762f6f8ee58af6eef53c128f8671a` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "b5419ea9e47051c0c677a8fdad3d06e45f9b5fef09c101edc8dcac1a2c8c3eb7", "decoded_bytes": 6000, "decoded_sha256": "a578fb37dc247ac5fa31cd733ec80051bf3170e302af832330d496f112aeb71d"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "1a17aeebc6b6547761915a3afd4b80d1db5250dc8368a6ec5d33754458174506", "decoded_bytes": 6000, "decoded_sha256": "1ad75ae9306f6821fa9315c8ad29a478f305bdf30bda893dc83dc402db4f43ef"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "570019aad0e83951e08a306ba880a81b40602bad51b5f34d99ca120ace128215", "decoded_bytes": 6000, "decoded_sha256": "b6603fb5cf2e116dc1e4cd1da84031f0eaf0423e6a65f21c76da70ad5bf5684c"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "cbf9bca7782b7f6cdebb3fb83d9c215ca3a45460f75bd0c7b5a777f2821ea2f0", "decoded_bytes": 6000, "decoded_sha256": "740a466376fe757408edd9f913cfdc7512eb329ee994fbd98a558188f665c7fd"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "5c5213a6b46deda16594bf5a5666c63e10d30fc4cf4c30900cad543c9a56984b", "decoded_bytes": 6000, "decoded_sha256": "cf1b017682affb2a32c9c08d2fe5c35ff1142d82787ae83722414111fd0a035a"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "4a7fb544fc1842ed145ef469406e0544557ccd4874a6c3ad84f2c729807dbf80", "decoded_bytes": 6000, "decoded_sha256": "f3178ff4680135bf3ff9a43be7ef3db88d001c1bf46d7ad158a7aec2487e3331"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "be0143ee42c452aff58fc460a8bbf5b6368cb6f2a2c5e1c482c348bf724e4804", "decoded_bytes": 6000, "decoded_sha256": "bf129b240995700c614a3b109ba270acf905c44706df9c601c1f202a9e7b9b98"}, {"part": "part08.txt", "chars": 3500, "text_sha256": "8f627aae7b5da41a2039d77bd7857bd44e16d98e8b628aec81a5720f23e6642d", "decoded_bytes": 2624, "decoded_sha256": "e66678f4f81f1372dc90a813e443773e708762f6f8ee58af6eef53c128f8671a"}]
```

