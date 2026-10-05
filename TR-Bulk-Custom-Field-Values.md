# Toplu Ã–zel Alan DeÄŸerleri

[English](Bulk-Custom-Field-Values) | [TÃ¼rkÃ§e](TR-Bulk-Custom-Field-Values)

YÃ¶nlek, seÃ§ili etkin gÃ¶revlerde dÃ¼zenlenebilir Ã–zel Alan deÄŸerlerini toplu ayarlama/temizleme iÅŸlemlerini destekler. Bu sayfa ``e27991fe376d1376cfc042ea05f591dc7f1ddbe6`` ana dal commit'iyle gelen tarayÄ±cÄ±-yerel davranÄ±ÅŸÄ± belgeler.

## Desteklenen deÄŸer tÃ¼rleri

- Metin mevcut kÄ±rpma normalizasyonunu kullanÄ±r.
- SayÄ± sonlu sayÄ±sal deÄŸer gerektirir.
- Onay kutusu boolean deÄŸer gerektirir.
- Tarih kesin ``YYYY-MM-DD`` takvim doÄŸrulamasÄ±nÄ± korur.
- SeÃ§im tÃ¼rÃ¼, ilgili alanda halen bulunan bir seÃ§enek kimliÄŸi gerektirir.
- FormÃ¼l tÃ¼retilmiÅŸ/salt okunur kalÄ±r ve toplu dÃ¼zenleyicide sunulmaz.

Reducer, seÃ§ili gÃ¶revleri gÃ¼ncellemeden Ã¶nce alanÄ± ve deÄŸeri doÄŸrular. Yinelenen Ã§aÄŸÄ±ran gÃ¶rev kimlikleri seÃ§im kÃ¼mesinde tekilleÅŸtirilir. TÃ¼r geÃ§iÅŸi, uyumsuz saklÄ± deÄŸerlerin sonraki yazmalardan Ã¶nce temizlenmesi kuralÄ±nÄ± korur. Her toplu Ã–zel Alan komutu Workspace store sÄ±nÄ±rÄ±ndan bir kez geÃ§er.

```mermaid
flowchart LR
    S[GÃ¶rÃ¼nÃ¼r gÃ¶revleri seÃ§] --> F[DÃ¼zenlenebilir Ã–zel AlanÄ± seÃ§]
    F --> V[Tipli deÄŸeri gir veya Temizle]
    V --> N[Mevcut alan normalizatÃ¶rÃ¼]
    N -->|GeÃ§ersiz| X[Ä°ÅŸlemin tamamÄ±nÄ± reddet]
    N -->|GeÃ§erli| D[SeÃ§ili gÃ¶rev kimliklerini tekilleÅŸtir]
    D --> M[Tek toplu Workspace dispatch]
```
## ArayÃ¼z gÃ¶rÃ¼ntÃ¼sÃ¼

![Toplu Ã–zel Alan DeÄŸerleri](ui-bulk-custom-field-values.png)
