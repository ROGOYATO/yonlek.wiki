# Mimari

[[English|Architecture]] · **Türkçe**

`mermaid
flowchart TD
    Browser[BrowserApp] --> Root[WorkspaceRoot]
    Root --> Views[Görünümler ve UI panelleri]
    Views --> Commands[WorkspaceCommands]
    Commands --> Store[WorkspaceStore]
    Store --> Domain[Domain reducer ve kurallar]
    Store --> Persistence[Sürümlü tarayıcı kalıcılığı]
    Store --> Reporting[Saf raporlama]
    Reporting --> Dashboard[Dashboard view model]
`

Doğrulama ve değişiklik kuralları domain katmanına aittir. UI bileşenleri WorkspaceCommands kullanır; Workspace storage'a doğrudan yazmaz. Raporlama, Dashboard değerleri, Knowledge bölüm gruplaması ve ilişki özetleri türetilmiş veridir.

Sunucu/hesap/senkronizasyon/veritabanı fazı tarayıcı-yerel yol haritası tamamlandıktan ve son veri modeli yeniden incelendikten sonra planlanacaktır.
