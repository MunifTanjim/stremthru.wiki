# Upstream Addon Transformer

## Extractor

**Torrentio**

```
name
(?i)^(?:\[(?<debrid>\w+?)(?<cached>\+?)\] )?(?<addon>\w+)\n(?<resolution>[^kp]+[kp])?(?: 3D(?: SBS))?(?: (?<hdr>.+))?

description
^(?<title>.+)\n(?:(?<filename>[^👤].+)\n)?👤.+ 💾 (?<size>.+) ⚙️ (?<site>\w+)(?:\n(?<lang>.+))?$

url
(?i)\/(?<hash>[a-f0-9]{40})\/[^/]+\/(?<fileidx>\d+)\/

bingeGroup
(?i)(?<codec>hevc|avc|mpeg|xvid|av1|x264|x265|h264|h265)
(?i)(?<bitdepth>\d+bit)
(?i)(?<quality>cam|scr|dvd|vhs|r5|(?:\w+(?:rip|ray|mux|tv))|(?:(?:tele|web)[\w-]+))
```

## Template

### Name

```
{{if ne .Debrid ""}}[{{if .IsCached}}⚡️{{end}}{{.Debrid}}]
{{end}}{{.Addon}}
{{.Resolution}}
```

### Description

```
🎥 {{.Quality}}{{if ne .Codec ""}} 🎞️ {{.Codec}}{{end}}
{{if ne .Size ""}}📦 {{.Size}} {{end}}{{if ne .HDR ""}}📺 {{.HDR}}{{end}}{{if ne .Filename ""}}
📄 {{.Filename}}{{end}}
```