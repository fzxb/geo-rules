# rule-set

> Generated from the [`main`](https://github.com/fzxb/geo-rules/tree/main) branch by GitHub Actions. Do not edit.

`2026-12-26T01:00:08Z` · sing-box `1.14.11` · source format v3 · 47 rule-sets · 150,573 domains · 34,622 prefixes · 5.6 MiB

Counts are per rule-set; service and collection layers overlap.

## Usage

```jsonc
{
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "cn-domain",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/cn.srs",
        "http_client": "proxy",
        "update_interval": "1d"
      }
    ],
    "rules": [
      { "rule_set": ["cn-domain"], "outbound": "direct" }
    ],
    "final": "proxy"
  }
}
```

`format` may be omitted for `.json`/`.srs` URLs.

## Rule-sets

| Rule-set | Type | Entries | JSON | SRS |
| --- | --- | ---: | ---: | ---: |
| `domain/gfw` | domain | 4,412 | [105.3 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/gfw.json) | [28.0 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/gfw.srs) |
| `domain/privacy` | domain | 1,708 | [39.5 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/privacy.json) | [10.7 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/privacy.srs) |
| `domain/cn` | domain | 108,353 | [2.9 MiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/cn.json) | [417.3 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/cn.srs) |
| `domain/private` | domain | 50 | [1.6 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/private.json) | [444 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/private.srs) |
| `domain/ads` | domain | 910 | [25.5 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/ads.json) | [7.2 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/ads.srs) |
| `domain/cn-global` | domain | 1,228 | [35.9 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/cn-global.json) | [9.6 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/cn-global.srs) |
| `domain/global` | domain | 23,423 | [586.6 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/global.json) | [139.0 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/global.srs) |
| `domain/service/google` | domain | 824 | [19.8 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/google.json) | [5.9 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/google.srs) |
| `domain/service/youtube` | domain | 177 | [4.3 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/youtube.json) | [1.1 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/youtube.srs) |
| `domain/service/netflix` | domain | 28 | [1.0 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/netflix.json) | [344 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/netflix.srs) |
| `domain/service/disney` | domain | 222 | [6.1 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/disney.json) | [2.2 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/disney.srs) |
| `domain/service/spotify` | domain | 25 | [897 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/spotify.json) | [361 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/spotify.srs) |
| `domain/service/telegram` | domain | 21 | [564 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/telegram.json) | [248 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/telegram.srs) |
| `domain/service/twitter` | domain | 24 | [667 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/twitter.json) | [284 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/twitter.srs) |
| `domain/service/ai` | domain | 254 | [7.4 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/ai.json) | [2.4 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/ai.srs) |
| `domain/service/github` | domain | 60 | [2.4 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/github.json) | [727 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/github.srs) |
| `domain/service/apple` | domain | 1,360 | [38.7 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/apple.json) | [12.3 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/apple.srs) |
| `domain/service/microsoft` | domain | 512 | [14.0 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/microsoft.json) | [4.8 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/microsoft.srs) |
| `domain/service/steam` | domain | 44 | [1.5 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/steam.json) | [611 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/steam.srs) |
| `domain/service/tiktok` | domain | 39 | [1.2 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/tiktok.json) | [482 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/tiktok.srs) |
| `domain/service/meta` | domain | 478 | [12.8 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/meta.json) | [3.7 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/meta.srs) |
| `domain/service/discord` | domain | 28 | [906 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/discord.json) | [408 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/discord.srs) |
| `domain/service/twitch` | domain | 35 | [1.4 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/twitch.json) | [438 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/twitch.srs) |
| `domain/service/reddit` | domain | 13 | [424 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/reddit.json) | [193 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/reddit.srs) |
| `domain/service/epicgames` | domain | 31 | [966 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/epicgames.json) | [405 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/epicgames.srs) |
| `domain/service/amazon` | domain | 182 | [4.7 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/amazon.json) | [1.7 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/service/amazon.srs) |
| `domain/proxy` | domain | 6,171 | [152.0 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/proxy.json) | [39.5 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/domain/proxy.srs) |
| `ip/cn` | ip | 12,834 | [345.6 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/cn.json) | [53.7 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/cn.srs) |
| `ip/cn4` | ip | 7,190 | [186.8 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/cn4.json) | [26.3 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/cn4.srs) |
| `ip/cn6` | ip | 5,644 | [158.9 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/cn6.json) | [26.1 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/cn6.srs) |
| `ip/private` | ip | 27 | [712 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/private.json) | [211 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/private.srs) |
| `ip/gfw` | ip | 1 | [101 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/gfw.json) | [32 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/gfw.srs) |
| `ip/service/telegram` | ip | 11 | [374 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/telegram.json) | [117 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/telegram.srs) |
| `ip/service/cloudflare` | ip | 22 | [653 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/cloudflare.json) | [221 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/cloudflare.srs) |
| `ip/service/google` | ip | 148 | [3.8 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/google.json) | [851 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/google.srs) |
| `ip/service/gcloud` | ip | 501 | [12.9 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/gcloud.json) | [1.1 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/gcloud.srs) |
| `ip/service/aws` | ip | 217 | [5.9 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/aws.json) | [1.0 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/aws.srs) |
| `ip/service/github` | ip | 171 | [4.7 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/github.json) | [794 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/github.srs) |
| `ip/service/netflix` | ip | 254 | [7.5 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/netflix.json) | [529 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/netflix.srs) |
| `ip/service/twitter` | ip | 14 | [467 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/twitter.json) | [165 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/twitter.srs) |
| `ip/service/steam` | ip | 32 | [965 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/steam.json) | [225 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/steam.srs) |
| `ip/service/meta` | ip | 36 | [1016 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/meta.json) | [268 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/meta.srs) |
| `ip/service/tiktok` | ip | 180 | [4.9 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/tiktok.json) | [617 B](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/service/tiktok.srs) |
| `ip/operator/telecom` | ip | 3,008 | [79.5 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/operator/telecom.json) | [11.4 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/operator/telecom.srs) |
| `ip/operator/unicom` | ip | 2,557 | [68.4 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/operator/unicom.json) | [9.5 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/operator/unicom.srs) |
| `ip/operator/mobile` | ip | 1,197 | [31.8 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/operator/mobile.json) | [4.6 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/operator/mobile.srs) |
| `ip/operator/cernet` | ip | 578 | [14.9 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/operator/cernet.json) | [1.3 KiB](https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/ip/operator/cernet.srs) |

## Verification

Every file's SHA-256 is recorded in [`manifest.json`](manifest.json):

```bash
curl -sL https://raw.githubusercontent.com/fzxb/geo-rules/rule-set/manifest.json | jq -r '.rulesets[].files.srs.sha256'
```

## Sources

| Source | Kind | Revision |
| --- | --- | --- |
| `aws_ip` | `aws_ipranges` | `-` |
| `bgp_v4` | `ip2asn` | `-` |
| `bgp_v6` | `ip2asn` | `-` |
| `cernet` | `cidr` | `47dc9c6d7678` |
| `china4` | `cidr` | `47dc9c6d7678` |
| `china46` | `cidr` | `47dc9c6d7678` |
| `china6` | `cidr` | `47dc9c6d7678` |
| `china_domain` | `dnsmasq_china` | `cec9ce1eb38b` |
| `cloudflare_ip` | `cloudflare` | `-` |
| `dlc` | `dlc` | `20261225104325` |
| `gcloud_ip` | `google_ipranges` | `-` |
| `geo_cn` | `dbip_country` | `-` |
| `gfwlist` | `gfwlist` | `089629908511` |
| `github_ip` | `github_meta` | `-` |
| `google_ip` | `google_ipranges` | `-` |
| `iana_private_names` | `iana_special_domains` | `-` |
| `iana_private_reverse` | `iana_locally_served_zones` | `-` |
| `iana_v4_special` | `iana_special` | `-` |
| `iana_v6_special` | `iana_special` | `-` |
| `mobile` | `cidr` | `47dc9c6d7678` |
| `rir_afrinic` | `rir` | `-` |
| `rir_apnic` | `rir` | `-` |
| `rir_arin` | `rir` | `-` |
| `rir_lacnic` | `rir` | `-` |
| `rir_ripe` | `rir` | `-` |
| `telecom` | `cidr` | `47dc9c6d7678` |
| `telegram_ip` | `cidr` | `-` |
| `unicom` | `cidr` | `47dc9c6d7678` |
