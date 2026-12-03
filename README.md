<!--
  IPTV-ORG repository landing page.
  Playlist tables and generated counts are maintained in PLAYLISTS.md.
-->

<div align="center">

<a href="https://iptv-org.github.io/iptv/index.m3u"><img src="https://img.shields.io/badge/▶%20MASTER%20PLAYLIST-Open%20All%20Channels-0969DA?style=for-the-badge" alt="Open the master playlist"></a>

<br><br>

<img src=".readme/hero.svg" alt="IPTV-ORG — Global TV Channels, One Place" width="100%">

# 🌍 IPTV-ORG

### Worldwide Live TV · M3U / M3U8 · Open Channel Directory

A community-driven directory of publicly available television streams from around the world. Explore channels by **country, language, category, region, and source**.

![Public](https://img.shields.io/badge/Access-Public-238636?style=flat-square)
![M3U](https://img.shields.io/badge/Format-M3U%20%2F%20M3U8-0969DA?style=flat-square)
![Worldwide](https://img.shields.io/badge/Coverage-Worldwide-8957E5?style=flat-square)
![Community](https://img.shields.io/badge/Project-Community--maintained-DA6B22?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/Automation-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Unlicense](https://img.shields.io/badge/License-Unlicense-lightgrey?style=flat-square)

[📺 Master Playlist](https://iptv-org.github.io/iptv/index.m3u) ·
[🗂️ Playlist Catalogue](PLAYLISTS.md) ·
[🌐 Country Playlists](https://iptv-org.github.io/iptv/index.country.m3u) ·
[🤝 Contributing](CONTRIBUTING.md) ·
[❓ FAQ](FAQ.md)

[![GitHub Stars](https://img.shields.io/github/stars/saeidrahmanbd/IPTV-ORG?style=for-the-badge&label=GitHub%20Stars&logo=github&color=F5C542)](https://github.com/saeidrahmanbd/IPTV-ORG/stargazers)
[![Forks](https://img.shields.io/github/forks/saeidrahmanbd/IPTV-ORG?style=for-the-badge&label=Forks&color=8957E5)](https://github.com/saeidrahmanbd/IPTV-ORG/network/members)
[![Last commit](https://img.shields.io/github/last-commit/saeidrahmanbd/IPTV-ORG/master?style=for-the-badge&label=Last%20updated&color=238636)](https://github.com/saeidrahmanbd/IPTV-ORG/commits/master)

</div>

---

## 📌 Start here

The master playlist contains the combined channel collection in M3U format. Add its URL to an M3U-compatible player to browse the available streams.

<div align="center">

**MASTER PLAYLIST**

```text
https://iptv-org.github.io/iptv/index.m3u
```

[Open the master playlist](https://iptv-org.github.io/iptv/index.m3u)

</div>

## ✨ Explore playlists

Choose a playlist view that suits the way you browse television channels.

| Browse by | What you'll find | Playlist |
|:---|:---|:---|
| 🌐 **Country** | Channels grouped by country | [Country index](https://iptv-org.github.io/iptv/index.country.m3u) |
| 🗺️ **Region** | Channels grouped by broadcast region | [Region index](https://iptv-org.github.io/iptv/index.region.m3u) |
| 🎭 **Category** | Movies, music, news, sports, documentary, education, lifestyle and more | [Category index](https://iptv-org.github.io/iptv/index.category.m3u) |
| 🗣️ **Language** | Channels grouped by broadcast language | [Language index](https://iptv-org.github.io/iptv/index.language.m3u) |
| 📡 **Source** | Source-specific playlist collections | [Source catalogue](PLAYLISTS.md#grouped-by-sources) |

For individual playlists and the complete directory, visit the **[Playlist Catalogue](PLAYLISTS.md)**.

## 🚀 Quick start

1. Choose the [master playlist](https://iptv-org.github.io/iptv/index.m3u) or select a playlist from the catalogue.
2. Copy the HTTPS playlist URL.
3. Open an IPTV or media player that supports M3U/M3U8.
4. Add the URL as a network playlist and let the player load the channels.

### Compatible players

| Player | Supported platforms |
|:---|:---|
| [VLC](https://www.videolan.org/vlc/) | Windows, macOS, Linux, Android, iOS |
| [Kodi](https://kodi.tv/) | Windows, macOS, Linux, Android and more |
| [TiviMate](https://tivimate.com/) | Android TV |
| Other M3U-compatible players | Depends on the application |

Player features and setup steps may vary. IPTV-ORG is an independent project and is not affiliated with these applications.

## 🧩 Project ecosystem

IPTV-ORG is part of an open-data ecosystem. Playlist files, channel metadata, and electronic programme guides are maintained as related but separate resources.

| Project | Purpose |
|:---|:---|
| [iptv-org/iptv](https://github.com/iptv-org/iptv) | Public television stream references and generated playlists |
| [iptv-org/database](https://github.com/iptv-org/database) | Channel identities and metadata |
| [iptv-org/epg](https://github.com/iptv-org/epg) | Electronic Programme Guide sources |
| [iptv-org/api](https://github.com/iptv-org/api) | API access to project data |
| [iptv-org/awesome-iptv](https://github.com/iptv-org/awesome-iptv) | IPTV players and related resources |

A channel record in the database does not guarantee that a playable stream is available. EPG schedules are maintained separately and may not be available for every channel.

## 🛠️ Development

This repository includes Node.js and TypeScript tooling for preparing, generating, formatting, and validating playlist data. GitHub Actions workflows support repeatable project tasks.

### Requirements

- Git
- Node.js
- npm

### Local setup

```bash
git clone https://github.com/saeidrahmanbd/IPTV-ORG.git
cd IPTV-ORG
npm install
```

### Common commands

| Command | Description |
|:---|:---|
| `npm run api:load` | Load project API data |
| `npm run playlist:update` | Update playlist data |
| `npm run playlist:generate` | Generate playlist outputs |
| `npm run playlist:format` | Format playlist data |
| `npm run playlist:validate` | Validate playlists |
| `npm run playlist:lint` | Run M3U lint checks |
| `npm run playlist:test` | Run playlist tests |
| `npm test` | Run the test suite |
| `npm run lint` | Lint scripts and tests |

Some commands may require network access or repository-specific configuration. Review the relevant scripts and workflow files before running maintenance tasks.

## 🤝 Contributing

Contributions help improve channel information, stream references, and playlist quality.

1. Read the [Contributing Guide](CONTRIBUTING.md).
2. Check whether the channel or stream already exists.
3. Verify the stream ID and direct stream URL.
4. Check stability, geographic restrictions, and tokenization.
5. Use the appropriate issue template or submit a focused pull request.

<div align="center">

[![Report a problem](https://img.shields.io/badge/🐞%20REPORT%20A%20PROBLEM-DA3633?style=for-the-badge)](https://github.com/saeidrahmanbd/IPTV-ORG/issues)
[![Contribute](https://img.shields.io/badge/🤝%20CONTRIBUTE-238636?style=for-the-badge)](https://github.com/saeidrahmanbd/IPTV-ORG/pulls)
[![Contribution guide](https://img.shields.io/badge/📖%20CONTRIBUTION%20GUIDE-0969DA?style=for-the-badge)](CONTRIBUTING.md)

</div>

Do not include private credentials, passwords, subscription details, or access tokens in issues or pull requests.

## ❓ Frequently asked questions

<details>
<summary><strong>Is IPTV-ORG an IPTV subscription service?</strong></summary>

No. IPTV-ORG is a public playlist directory. It does not sell subscriptions, provide user accounts, or guarantee access to channels.

</details>

<details>
<summary><strong>Does IPTV-ORG host television broadcasts?</strong></summary>

No. The repository provides references to streams hosted by third parties. Playback is handled by the user's player and the external stream provider.

</details>

<details>
<summary><strong>Why is a channel listed in the database but missing from a playlist?</strong></summary>

The channel database contains channel information; it is not a list of confirmed playable streams. A channel appears in a playlist only when an eligible stream reference is available for the generated output.

</details>

<details>
<summary><strong>Why might a stream stop working?</strong></summary>

External providers can change or remove streams, impose geographic restrictions, or experience outages. Continuous availability cannot be guaranteed.

</details>

<details>
<summary><strong>Does every channel include programme schedules?</strong></summary>

No. EPG coverage depends on separate schedule sources and channel matching. Visit the [EPG project](https://github.com/iptv-org/epg) for programme-guide information.

</details>

<details>
<summary><strong>Can I request a channel or report a correction?</strong></summary>

Yes. Follow the [Contributing Guide](CONTRIBUTING.md) and use the appropriate issue template. Requests must meet the project's stream and metadata requirements.

</details>

## ⚖️ Responsible use

This repository provides playlist references and related project data. It does not host, control, or transmit the third-party broadcasts referenced by those playlists. Stream availability, content, geographic access, and service terms are determined by the respective providers.

Channel names, logos, trademarks, programme information, stream endpoints, and broadcast content may be owned or controlled by third parties. Their inclusion does not imply ownership, endorsement, authorization, or official affiliation.

Users are responsible for complying with applicable laws, copyright requirements, geographic restrictions, and third-party service terms. Rights holders may raise concerns through the repository's available project channels.

## 📜 License

The repository includes an [Unlicense](LICENSE) dedication for material covered by it. Third-party channel identities, logos, trademarks, stream endpoints, and linked content remain subject to their respective owners' rights and terms.

---

<div align="center">

### ⭐ Support open IPTV data

If this collection is useful, consider starring the repository and sharing it with other IPTV enthusiasts.

[![Star this repository](https://img.shields.io/badge/⭐%20STAR%20THIS%20REPOSITORY-F5C542?style=for-the-badge&logo=github&logoColor=181717)](https://github.com/saeidrahmanbd/IPTV-ORG/stargazers)

**Maintained by [Saeid Rahman](https://github.com/saeidrahmanbd)**

[Project Website](https://iptv-org.github.io/) ·
[Playlist Catalogue](PLAYLISTS.md) ·
[Back to top](#-iptv-org)

</div>
