# Upstream Addon Transformer

## Extractor

### Torrentio

```
name
(?i)^(?:\[(?<debrid>\w+?)(?<cached>\+?)\] )?(?<addon>\w+)\n(?<resolution>[^kp]+[kp])?(?: 3D(?: SBS))?(?: (?<hdr>.+))?

description
^(?<title>.+)\n(?:(?<filename>[^👤].+)\n)?👤.+ 💾 (?<size>.+) ⚙️ (?<site>\w+)(?:\n(?<lang>.+))?$

bingeGroup
(?i)(?<codec>hevc|avc|mpeg|xvid|av1|x264|x265|h264|h265)
(?i)(?<bitdepth>\d+bit)
(?i)(?<quality>cam|scr|dvd|vhs|r5|(?:\w+(?:rip|ray|mux|tv))|(?:(?:tele|web)[\w-]+))

url
(?i)\/(?<hash>[a-f0-9]{40})\/[^/]+\/(?<fileidx>\d+)\/
```

### Mediafusion

```
name
(?i)^(?<addon>\w+(?: \| [^ ]+)?) (?:P2P|(?<debrid>[A-Z]{2})) (?:N\/A|(?<resolution>[^kp]+[kp])) (?<cached>⚡️)?

description
(?i)(?:📂 (?<title>.+)\n)?💾 (?<size>.+?)(?: 👤 \d+)?\n.+\n🔗 (?<site>.+?)(?: 🧑‍💻 |$)

bingeGroup
(?i)-(?:🎨 (?<hdr>[^ ]+))? ?📺 (?<quality>cam|scr|dvd|vhs|r5|(?:\w+(?:rip|ray|mux|tv))|(?:(?:tele|web)[\w-]*?))(?: ?🎞️ (?<codec>[^- ]+))?(?: ?🎵 .+)?-(?:N\/A|(?:\d+[kp]))

url
\/stream\/(?<hash>[a-f0-9]{40})\/
```

### Debridio

```
name
(?i)^(?:\[(?<debrid>\w+?)(?<cached>\+?)\] \n)?(?<addon>\w+) (?:Other|(?<resolution>\d[^kp]*[kp]))

description
^(?<title>.+?) ?\n(?:(?<filename>.+?) ?\n)?⚡? 📺 (?<resolution>[^ ]+) 💾 (?<size>[\d.]+ [^ ]+) (?:👤 \d+)? ⚙️ (?<site>[^ ]+)

url
\/(?<hash>[a-f0-9]{40})(?:\/(?<season>\d+)\/(?<episode>\d+))?
```

### Orion

```
name
(?:🪐 (?<addon>\w+) 📺 (?<resolution>\w+))|(?:(?<cached>🚀) (?<addon>\w+)\n\[(?<debrid>[^\]]+)\])

description
(?<title>.+)\n(?:📺(?<resolution>.+?) )?💾(?<size>[0-9.]+ [^ ]+) (?:👤\d+ )?🎥(?<codec>\w+) 🔊.+\n👂.+ ☁️(?<site>.+)
```

## Template

### Example

**Name**

```
{{if ne .Debrid ""}}[{{if .IsCached}}⚡️{{end}}{{.Debrid}}]
{{end}}{{.Addon}}
{{.Resolution}}
```

**Description**

```
{{if ne .Quality ""}}🎥 {{.Quality}} {{end}}{{if ne .Codec ""}}🎞️ {{.Codec}}{{end}}
{{if ne .Size ""}}📦 {{.Size}} {{end}}{{if ne .HDR ""}}📺 {{.HDR}}{{end}}{{if ne .Filename ""}}
📄 {{.Filename}}{{else if ne .Title ""}}
📁 {{.Title}}
{{end}}
```