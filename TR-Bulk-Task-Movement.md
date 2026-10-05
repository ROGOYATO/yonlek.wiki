# Toplu GÃ¶rev TaÅŸÄ±ma

[English](Bulk-Task-Movement) | [TÃ¼rkÃ§e](TR-Bulk-Task-Movement)

YÃ¶nlek, seÃ§ili gÃ¶revler iÃ§in atomik toplu Project ve List taÅŸÄ±ma iÅŸlemlerini destekler. Bu sayfa ``9b53d79b18af163bce6c7f4c6c07f140351bfdeb`` ana dal commit'iyle gelen tarayÄ±cÄ±-yerel davranÄ±ÅŸÄ± belgeler.

## Project taÅŸÄ±ma

- Tek toplu Project komutu seÃ§ili gÃ¶rev kimliklerini ve hedef Project'i alÄ±r.
- SeÃ§ilen kÃ¶k gÃ¶revler tÃ¼m alt gÃ¶revleriyle birlikte taÅŸÄ±nÄ±r.
- Yinelenen gÃ¶rev kimlikleri tekilleÅŸtirilir.
- Project deÄŸiÅŸtiÄŸinde eski Project'e ait List baÄŸlantÄ±larÄ± temizlenir.
- SeÃ§ilmemiÅŸ ebeveyninden farklÄ± Project'e taÅŸÄ±nmaya Ã§alÄ±ÅŸÄ±lan alt gÃ¶rev hiyerarÅŸiyi bozmamak iÃ§in reddedilir.
- Task Activity, gerÃ§ekten taÅŸÄ±nan gÃ¶revleri iÅŸlem Ã¶ncesi Workspace sÄ±rasÄ±yla kaydeder.

```mermaid
flowchart LR
    S[GÃ¶rÃ¼nÃ¼r gÃ¶revleri seÃ§] --> P[Hedef Project'i seÃ§]
    P --> C[Tek toplu Project komutu]
    C --> U[SeÃ§ili alt aÄŸaÃ§larÄ± birleÅŸtir]
    U --> V{HiyerarÅŸi geÃ§erli mi?}
    V -->|HayÄ±r| X[Atomik olarak reddet]
    V -->|Evet| M[GÃ¶revleri taÅŸÄ± ve uyumsuz List baÄŸlarÄ±nÄ± temizle]
    M --> A[SÄ±ralÄ± Activity kayÄ±tlarÄ±nÄ± ekle]
```

## List taÅŸÄ±ma

BoÅŸ olmayan bir List yalnÄ±zca seÃ§ili tÃ¼m gÃ¶revler o List'in Project'ine aitse uygulanabilir. Bu nedenle arayÃ¼z, tek Project'ten seÃ§ilen gÃ¶revler iÃ§in uyumlu List'leri gÃ¶sterir. FarklÄ± Project'lerden gÃ¶revler birlikte seÃ§ilmiÅŸse kullanÄ±labilen tek toplu List iÅŸlemi aÃ§Ä±k List temizlemedir.

```mermaid
flowchart LR
    S[SeÃ§ili gÃ¶revler] --> Q{Tek Project mi?}
    Q -->|Evet| L[Uyumlu List'ler ve No list]
    Q -->|HayÄ±r| N[YalnÄ±z No list]
    L --> A[Tek toplu List komutu]
    N --> A
    A --> V[TÃ¼m seÃ§imi doÄŸrula]
    V --> M[Atomik uygula]
    M --> H[SÄ±ralÄ± Activity kayÄ±tlarÄ±nÄ± ekle]
```
## ArayÃ¼z gÃ¶rÃ¼ntÃ¼sÃ¼

![Toplu gÃ¶rev taÅŸÄ±ma](ui-bulk-task-movement.png)
