# Python'da Liste Dilimleme

## Nerede karşılaştım?
Haftalık ders tekrarı yaparken bir listedeki belirli aralığı kopyalamam gereken bir alıştırmada karşılaştım.

## Ne öğrendim?
Dilimleme ifadesinin başlangıç ve bitiş indeksleriyle orijinal listeyi bozmadan yeni bir alt liste döndürdüğünü öğrendim.

## Örnek
```python
notlar = [50, 65, 80, 90, 100]
ilk_uc = notlar[:3]
print(ilk_uc)  # [50, 65, 80]
## Kaynak
[Python Resmi Dokümantasyonu - Lists](https://docs.python.org/3/tutorial/introduction.html)
