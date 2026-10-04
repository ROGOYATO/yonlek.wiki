# Görev İlişkileri

[[English|Task-Relationships]] · **Türkçe**

Görev ilişkileri, sabit Task kimlikleri arasında Workspace seviyesinde tutulan kenarlardır.

| Tür | Yön | Arayüzde ters görünüm | Döngü kuralı |
| --- | --- | --- | --- |
| locks | yönlü | Blocked by | dependency döngüleri reddedilir |
| 
elated | simetrik | iki Task tarafından aynı ilişki | dependency döngüsü anlamı yok |
| duplicates | yönlü | Duplicated by | dependency döngüsü anlamı yok |
| 
eferences | yönlü | Referenced by | dependency döngüsü anlamı yok |

`mermaid
flowchart LR
    A[Task A] -->|blocks| B[Task B]
    A -->|duplicates| C[Task C]
    A -->|references| D[Task D]
    A ---|related| E[Task E]
`


elated simetrik olduğu için uç noktaları canonical sıraya getirir. duplicates ve 
eferences kaynak/hedef yönünü korur. İlişki özetleri türetilir; ayrıca persist edilmez.

Task veya Project silinirse silinen Task'lara bağlı ilişki kenarları temizlenir. Archive ise kenarları korur; restore sonrasında aynı Task kimlikleriyle geri gelir.
