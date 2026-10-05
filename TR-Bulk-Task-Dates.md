# Toplu GÃ¶rev Tarihleri

[English](Bulk-Task-Dates) | [TÃ¼rkÃ§e](TR-Bulk-Task-Dates)

YÃ¶nlek, seÃ§ili etkin gÃ¶revler iÃ§in atomik toplu baÅŸlangÄ±Ã§ tarihi ve son tarih deÄŸiÅŸikliklerini destekler. Bu sayfa ``67b1f1dd37ee9f8b73539ac1a15735cf19ea8e56`` ana dal commit'iyle gelen tarayÄ±cÄ±-yerel davranÄ±ÅŸÄ± belgeler.

## DavranÄ±ÅŸ

- Toplu tarih iÅŸlemi yalnÄ±zca aÃ§Ä±kÃ§a seÃ§ilen gÃ¶rev kimliklerini hedefler; alt gÃ¶rev aÄŸaÃ§larÄ±na otomatik olarak yayÄ±lmaz.
- BaÅŸlangÄ±Ã§ tarihi ve son tarih seÃ§imin tamamÄ±nda ayrÄ± ayrÄ± atanabilir veya temizlenebilir.
- Yinelenen Ã§aÄŸÄ±ran kimlikleri reducer/Activity yolunda tekilleÅŸtirilir.
- Workspace iÅŸlemi kabul etmeden Ã¶nce seÃ§ilen her gÃ¶rev mevcut tekil gÃ¶rev tarih kurallarÄ±yla doÄŸrulanÄ±r.
- SeÃ§ili gÃ¶revlerden biri takvim veya baÅŸlangÄ±Ã§/son tarih aralÄ±ÄŸÄ± kuralÄ±nÄ± bozuyorsa iÅŸlemin tamamÄ± reddedilir.
- Son tarihin temizlenmesi mevcut tekil gÃ¶rev davranÄ±ÅŸÄ±nÄ± korur: son tarih gerektiren recurrence kuralÄ± da temizlenir.
- Her toplu tarih komutu Store sÄ±nÄ±rÄ±nÄ± tek dispatch ile geÃ§er.
- Task Activity deÄŸiÅŸen gÃ¶revleri iÅŸlem Ã¶ncesi Workspace sÄ±rasÄ±yla kaydeder.

```mermaid
flowchart LR
    S[GÃ¶rÃ¼nÃ¼r gÃ¶revleri seÃ§] --> D[BaÅŸlangÄ±Ã§ veya son tarih iÅŸlemini seÃ§]
    D --> C[Tek toplu tarih komutu]
    C --> V[Tekil gÃ¶rev tarih yardÄ±mcÄ±larÄ±yla aday gÃ¼ncellemeleri oluÅŸtur]
    V --> Q{SeÃ§ili tÃ¼m gÃ¶revler geÃ§erli mi?}
    Q -->|HayÄ±r| X[Ä°ÅŸlemin tamamÄ±nÄ± reddet]
    Q -->|Evet| M[TÃ¼m tarih deÄŸiÅŸikliklerini uygula]
    M --> A[SÄ±ralÄ± Activity kayÄ±tlarÄ±nÄ± ekle]
```

## Tarih temizleme

BaÅŸlangÄ±Ã§ tarihini temizlemek yalnÄ±zca baÅŸlangÄ±Ã§ tarihini kaldÄ±rÄ±r. Son tarihi temizlemek ise mevcut Task son-tarih invariant'Ä±yla aynÄ± ÅŸekilde varsa recurrence kuralÄ±nÄ± da kaldÄ±rÄ±r.
## ArayÃ¼z gÃ¶rÃ¼ntÃ¼sÃ¼

![Toplu gÃ¶rev tarihleri](ui-bulk-task-dates.png)
