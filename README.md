# Hi, I'm Gil Vicente 👋

**Software engineer · Linux developer · Open source contributor**  
São Paulo, Brazil 🇧🇷 · [LinkedIn](https://www.linkedin.com/in/gil-vicente-b-333a443a/) · [Mastodon](https://mastodon.social/@gilvbp) · [Email](mailto:gilvbp@gmail.com)

I’ve spent about 20 years writing Java. Today I design APIs, identity systems and data pipelines. My open source work starts with the Linux machine on my desk.

I run two identical RTX 3090s. That raised two questions I’ve worked on in code. How do I tell a game which GPU to use when both have the same name? And can I use the second GPU to generate frames while the first renders the game?

## Linux graphics

### [DXVK](https://github.com/doitsujin/dxvk) · Selecting a GPU by UUID

I added `DXVK_FILTER_DEVICE_UUID` to DXVK. It lets you select a specific Vulkan device even when a name filter matches both cards.

**Merged** · [Read the upstream commit](https://github.com/doitsujin/dxvk/commit/1e64bb8b8e45108f6d5599de8178ff01f5f7810a)

### [lsfg-vk](https://github.com/gilvbp/lsfg-vk) · Frame generation on a second GPU

In my fork, I added an NVLink transfer path so the second GPU can generate frames without routing image data through system RAM. This also gave me a way around a DMA-BUF import failure on my setup.

I tested the two cards in Cyberpunk 2077 at 4K. The benchmark notes separate measured game FPS from estimated output including generated frames.

**Experimental fork** · [Implementation](https://github.com/gilvbp/lsfg-vk/tree/feat/hud) · [NVLink setup and benchmarks](https://github.com/gilvbp/lsfg-vk/blob/feat/hud/docs/NVLink-Guide.md#cyberpunk-2077)

## Linux peripherals

### [ckb-next](https://github.com/ckb-next/ckb-next) · Corsair Scimitar RGB Elite Wireless

I added experimental support for the Scimitar RGB Elite Wireless. I traced a macro issue to how the daemon looked up button names and moved the mapping into the daemon, keeping the existing GUI keymaps intact for other Scimitar models.

I tested the side buttons, macros, scroll wheel, DPI and RGB lighting through the Slipstream receiver on Linux.

**Open pull request** · [Review PR #997](https://github.com/ckb-next/ckb-next/pull/997)

## Tools I work with

| Area | Technologies |
| --- | --- |
| Linux & graphics | C, C++, Vulkan, CUDA, Wine, Proton, Wayland |
| Backend & identity | Java, Kotlin, Node.js, Apigee, Ping Identity |
| Data engineering | Python, Scala, SQL, Apache Beam, Dataflow, BigQuery |
| Infrastructure | Google Cloud, Terraform, Bash |

## My Linux workstation

**AMD Ryzen Threadripper 7970X** · **2 × NVIDIA RTX 3090** connected via NVLink · 64 GB DDR5  
Arch Linux / CachyOS · GNOME on Wayland · Five monitors

I use this setup to investigate frame pacing, HDR and how applications share buffers across GPUs.

## 📈 GitHub stats

<p align="center">
  <img width="48%" src="./profile/stats.svg" alt="Commits, pull requests, reviews, issues and weekly contributions over the past year" />
  <img width="48%" src="./profile/languages.svg" alt="Most used languages by code size in my public repositories, excluding forks" />
</p>
