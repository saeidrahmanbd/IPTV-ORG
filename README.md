<!--
  IPTV-ORG — repository overview
  Keep playlist URLs and generated counts in sync with PLAYLISTS.md.
-->

<div align="center">

# 🌍 IPTV-ORG

### A community-maintained directory of publicly available live TV streams

Discover and organize television channels from around the world through structured M3U playlists, searchable channel metadata, and open contribution workflows.

![M3U](https://img.shields.io/badge/Format-M3U%2FM3U8-0969DA?style=flat-square)
![Global](https://img.shields.io/badge/Collection-Worldwide-238636?style=flat-square)
![Community](https://img.shields.io/badge/Model-Community--maintained-8957E5?style=flat-square)
![Automation](https://img.shields.io/badge/Automation-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/License-Unlicense-lightgrey?style=flat-square)

[**Browse Playlists**](PLAYLISTS.md) ·
[Channel Database](https://github.com/iptv-org/database) ·
[Contribution Guide](CONTRIBUTING.md) ·
[FAQ](FAQ.md)

</div>

---

## 📺 What is IPTV-ORG?

**IPTV-ORG** is a worldwide collection of links to publicly accessible live television streams. The repository organizes stream references into M3U playlists and uses structured channel information to make the collection easier to browse, maintain, and contribute to.

The project is designed for users of compatible IPTV applications and for contributors who want to help improve channel listings and stream references.

> IPTV-ORG is a playlist and data project — it is not a broadcaster, IPTV subscription, or video-hosting service.

## 🚀 Get started

1. Choose a playlist from the [complete playlist directory](PLAYLISTS.md).
2. Copy the playlist URL you want to use.
3. In a compatible media player, choose **Add playlist by URL** (wording varies by application).
4. Paste the URL and load the playlist.

### Main playlist

The combined playlist is available at:

```text
https://iptv-org.github.io/iptv/index.m3u
```

[Open the main playlist](https://iptv-org.github.io/iptv/index.m3u)

### Compatible players

M3U playlists are supported by many media players, including:

- [VLC](https://www.videolan.org/vlc/)
- [Kodi](https://kodi.tv/)
- [TiviMate](https://tivimate.com/)
- Other applications that support M3U/M3U8 network playlists

Player compatibility and playback depend on the application, network, stream provider, and geographic availability.

---

## 🗂️ Explore the playlists

IPTV-ORG publishes different playlist views so you can find channels in the way that suits you.

| Playlist view | Description |
|---|---|
| **All channels** | The combined collection of available streams |
| **By country** | Channels grouped by country or territory |
| **By category** | Channels grouped by content category |
| **By language** | Channels grouped by broadcast language |

Browse the **[Playlist Directory](PLAYLISTS.md)** for the current generated links and available files. Playlist contents and counts can change as channel data and stream references are updated.

## 🧭 Channel information and data

A playlist entry is more useful when it is connected to accurate channel metadata. IPTV-ORG works with the wider [iptv-org project ecosystem](https://github.com/iptv-org), including:

| Resource | Purpose |
|---|---|
| [Channel database](https://github.com/iptv-org/database) | Channel identities and metadata |
| [EPG project](https://github.com/iptv-org/epg) | Electronic Programme Guide resources |
| [API documentation](https://github.com/iptv-org/api) | Programmatic access to project data |
| [Awesome IPTV](https://github.com/iptv-org/awesome-iptv) | IPTV applications and useful resources |

For programme schedules, consult the [iptv-org/epg project](https://github.com/iptv-org/epg). EPG availability varies by channel and source; a channel appearing in a playlist does not guarantee that programme data is available.

## 🛠️ Project maintenance

The repository includes scripts and GitHub Actions workflows for maintaining playlist data and project documentation. The Node.js/TypeScript toolchain includes commands for:

- Loading API data and preparing playlist inputs.
- Formatting, updating, generating, exporting, and validating playlists.
- Running playlist linting and automated tests.
- Updating generated playlist documentation and reports.
- Validating issue and discussion submissions.

### Run locally

**Requirements:** Git, Node.js, and npm.

```bash
git clone https://github.com/saeidrahmanbd/IPTV-ORG.git
cd IPTV-ORG
npm install
```

Common project commands:

| Command | Purpose |
|---|---|
| `npm run playlist:update` | Update playlist data |
| `npm run playlist:generate` | Generate playlist outputs |
| `npm run playlist:format` | Format playlist data |
| `npm run playlist:validate` | Validate playlists |
| `npm run playlist:lint` | Run M3U lint checks |
| `npm run playlist:test` | Run playlist tests |
| `npm test` | Run the test suite |
| `npm run lint` | Lint TypeScript/JavaScript scripts |

Some commands depend on repository configuration, network access, and the appropriate GitHub credentials or environment. Review the scripts and workflow definitions before running maintenance operations.

---

## 🤝 Contributing

Community contributions help improve channel metadata, stream references, and playlist quality.

Before opening an issue or pull request:

1. Read the [Contributing Guide](CONTRIBUTING.md).
2. Check that the channel and stream are not already listed.
3. Confirm that the stream is a direct, publicly accessible live broadcast link and test it appropriately.
4. Check relevant requirements for stream IDs, geographic restrictions, tokenized URLs, and provider-specific links.
5. Use the appropriate issue template or submit a focused pull request.

Useful links:

- [Open an issue](https://github.com/saeidrahmanbd/IPTV-ORG/issues)
- [Browse pull requests](https://github.com/saeidrahmanbd/IPTV-ORG/pulls)
- [Project discussions](https://github.com/orgs/iptv-org/discussions)
- [FAQ](FAQ.md)
- [Contribution instructions](CONTRIBUTING.md)

Please do not submit private account credentials, passwords, access tokens, or subscription-only details.

## ❓ Frequently asked questions

<details>
<summary><strong>Is IPTV-ORG a free IPTV subscription?</strong></summary>

No. It is a public collection of playlist references. It does not sell subscriptions, provide customer accounts, or guarantee access to any channel.
</details>

<details>
<summary><strong>Does this repository host video streams?</strong></summary>

No. It contains references to streams hosted by third parties. Playback takes place through the user's chosen player and the external stream provider.
</details>

<details>
<summary><strong>Why does a channel appear in the database but not in a playlist?</strong></summary>

The channel database describes channels; playlists contain channels for which stream references are available and included in the generated outputs. A database entry does not necessarily mean a working stream is available.
</details>

<details>
<summary><strong>Why might a stream fail?</strong></summary>

Third-party streams can be offline, changed, restricted by region, or unavailable due to provider or network conditions. Availability is not guaranteed by this repository.
</details>

<details>
<summary><strong>Does every channel have an EPG?</strong></summary>

No. Programme-guide coverage depends on the availability and compatibility of external schedule sources. See the [EPG project](https://github.com/iptv-org/epg).
</details>

<details>
<summary><strong>Can I request a channel?</strong></summary>

Yes. Start with the [contribution guide](CONTRIBUTING.md) and use the appropriate issue template. Requests must meet the project's stream and metadata requirements.
</details>

---

## ⚖️ Legal and responsible use

This repository does not store or transmit television broadcasts. It provides references to streams that are hosted and operated by third parties. The repository maintainers do not control those external services, their availability, or the content they deliver.

Broadcaster names, channel logos, trademarks, programme information, and stream content may belong to their respective rights holders. Their appearance in a playlist does not imply ownership, endorsement, authorization, or affiliation.

Users are responsible for complying with applicable laws, copyright requirements, geographic restrictions, and the terms governing third-party streams. Rights holders may use the repository's [issue tracker](https://github.com/saeidrahmanbd/IPTV-ORG/issues) to raise concerns through the appropriate process.

## 📜 License

This repository contains an [Unlicense](LICENSE) dedication for the project's own code and other material covered by it. Third-party channel identities, logos, stream endpoints, and linked content remain subject to their respective owners' rights and terms.

---

<div align="center">

### Built around open data and community contributions

Maintained by **[Saeid Rahman](https://github.com/saeidrahmanbd)**

[⭐ Star this repository](https://github.com/saeidrahmanbd/IPTV-ORG) ·
[📺 Browse playlists](PLAYLISTS.md) ·
[⬆ Back to top](#-iptv-org)

</div>
