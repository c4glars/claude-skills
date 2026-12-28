# claude-skills

Claude Code için kendi skill'lerim. / My own skills for Claude Code.

| Skill | Ne zaman? | When? |
|---|---|---|
| [layer-by-layer-polish](skills/layer-by-layer-polish/SKILL.md) | Bir şey çalışıyor ama ucuz, düz ya da yarım duruyorsa; düzeltmeler puanı oynatmıyorsa | Something works but looks or feels cheap, or fixes no longer move the score |

## Kurulum / Install

Skill klasörünü `~/.claude/skills/` içine kopyala. / Copy the skill folder into `~/.claude/skills/`.

```powershell
Copy-Item -Recurse skills\layer-by-layer-polish "$env:USERPROFILE\.claude\skills\"
```

## Kaynak / Credit

`layer-by-layer-polish` fikrini ve 35 tekniğin çoğunun adını [timucin.hatipoglu'nun videosundan](https://www.instagram.com/reel/DhbQRpNIsQe/) aldı. Genel yöntem, açıklamalar ve maliyet notları sonradan yazıldı.

The idea and most of the 35 technique names come from [this video by timucin.hatipoglu](https://www.instagram.com/reel/DhbQRpNIsQe/). The general method, the explanations and the cost notes were written separately.
