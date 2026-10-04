# Toplu Görev Yaşam Döngüsü

[English](Bulk-Task-Lifecycle) | [Türkçe](TR-Bulk-Task-Lifecycle)

Yönlek, görevler için tek işlem sınırından geçen toplu geri yükleme ve açık onay gerektiren toplu silme davranışlarını destekler. Bu sayfa ``d778d0f0eeb66cfea420881d8f527f25a8e44a65`` ana dal commit'iyle gelen davranışı belgeler.

## İşlemler

| İşlem | Seçim | Alt görev davranışı | Store sınırı | Etkinlik geçmişi |
| --- | --- | --- | --- | --- |
| Toplu geri yükleme | Arşivlenmiş kök görevler | Seçilen her kökü ve arşivlenmiş alt görevlerini geri yükler | Tek dispatch | Değişen her görev için, işlem öncesi Workspace sırasıyla bir ``task.restored`` kaydı |
| Toplu silme | Görünür etkin görevler | Seçilen her kökü ve alt görevlerini siler | Onaydan sonra tek dispatch | Silinen her görev için, işlem öncesi Workspace sırasıyla bir ``task.deleted`` kaydı |

Çağıran taraftan gelen yinelenen görev kimlikleri alt ağaç birleşiminde tekilleştirilir. Toplu silme, silinen görevlere bağlı görev ilişkilerini ve Goal bağlantılarını da temizler.

## Silme onayı akışı

```mermaid
flowchart LR
    S[Görünür etkin görevleri seç] --> D[Seçilen görevleri sil]
    D --> C{Onay?}
    C -->|İptal| S
    C -->|Onayla| X[Tek toplu silme komutu]
    X --> R[Seçilen kökleri ve alt görevleri sil]
    R --> A[Sıralı etkinlik kayıtlarını ekle]
```

## Geri yükleme akışı

```mermaid
flowchart LR
    A[Arşivlenmiş görev kökleri] --> S[Kökleri seç]
    S --> R[Seçilen arşiv görevlerini geri yükle]
    R --> U[Alt ağaçları birleştir]
    U --> O[Tek toplu geri yükleme komutu]
    O --> E[Sıralı etkinlik kayıtlarını ekle]
```
## Arayüz görüntüsü

![Toplu görev yaşam döngüsü](ui-bulk-task-lifecycle.png)
