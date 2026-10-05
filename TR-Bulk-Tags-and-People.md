# Toplu Etiketler ve KiÅŸiler

[English](Bulk-Tags-and-People) | [TÃ¼rkÃ§e](TR-Bulk-Tags-and-People)

YÃ¶nlek, seÃ§ili etkin gÃ¶revler iÃ§in toplu Etiket ekleme/kaldÄ±rma ve KiÅŸi atama/kaldÄ±rma iÅŸlemlerini destekler. Bu sayfa ``da4feeea91d7461449c23dba8652a737d54758a1`` ana dal commit'iyle gelen tarayÄ±cÄ±-yerel davranÄ±ÅŸÄ± belgeler.

## DavranÄ±ÅŸ

- Toplu referans iÅŸlemleri yalnÄ±zca aÃ§Ä±kÃ§a seÃ§ilen gÃ¶rÃ¼nÃ¼r gÃ¶rev kimliklerini hedefler.
- Yinelenen gÃ¶rev kimlikleri tekilleÅŸtirilir; tekrar eden Ã§aÄŸÄ±ran girdisi aynÄ± Etiket veya KiÅŸi referansÄ±nÄ± Ã§oÄŸaltmaz.
- Etiket ekleme iÅŸlemi kabul edilirken ilgili Etiket mevcut olmalÄ±dÄ±r.
- KiÅŸi atama iÅŸlemi kabul edilirken ilgili KiÅŸi mevcut olmalÄ±dÄ±r.
- Etiket kaldÄ±rma ve KiÅŸi atamasÄ±nÄ± kaldÄ±rma idempotent'tir; referans daha Ã¶nce silinip gÃ¶revlerden temizlenmiÅŸ olsa da gÃ¼venle uygulanabilir.
- Her toplu Etiket/KiÅŸi komutu tek Workspace dispatch kullanÄ±r.
- Ä°ÅŸlemler alt gÃ¶rev aÄŸaÃ§larÄ±na geniÅŸlemez ve ikinci bir atama modeli oluÅŸturmaz.

```mermaid
flowchart LR
    S[GÃ¶rÃ¼nÃ¼r gÃ¶revleri seÃ§] --> R[Etiket veya KiÅŸi seÃ§]
    R --> O[Ekle/kaldÄ±r veya ata/atamayÄ± kaldÄ±r]
    O --> C[Tek toplu komut]
    C --> V{Ekleme veya atama mÄ±?}
    V -->|Evet| E{Referans mevcut mu?}
    E -->|HayÄ±r| X[Ä°ÅŸlemin tamamÄ±nÄ± reddet]
    E -->|Evet| M[TekilleÅŸtirilmiÅŸ gÃ¶rev kimliklerini gÃ¼ncelle]
    V -->|HayÄ±r| M
```
## ArayÃ¼z gÃ¶rÃ¼ntÃ¼sÃ¼

![Toplu Etiketler ve KiÅŸiler](ui-bulk-tags-people.png)
