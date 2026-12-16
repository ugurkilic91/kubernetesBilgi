# kubernetes Bilgi ve Rancher Bilgileri.

## Host Dns Tanımlama 
ConfigMaps > coredns

## Genel image link değiştir

https://xxx/v3/settings/shell-image

Kubectl Shell'in imajını buradan xxx/library/rancher/shell:v0.4.1 olarak değiştirmiştiniz. Sağ üstteki Edit ile değeri düzenleyip Show Request → Send Request ile kaydediyordunuz.

Rancher sistem imajlarının tamamının hangi registry'den çekileceğini belirleyen ayar ise şu adreste:

https://xxx/v3/settings/system-default-registry

Tüm ayarların listesini görmek için şu adresi açın:

https://xxx/v3/settings
