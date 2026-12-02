# pekin-uptime

Pekin Teknoloji ürünlerinin dışarıdan canlılık kontrolü. GitHub Actions 5 dakikada bir sağlık adreslerini dener
(`.github/workflows/uptime.yml`); bir adres art arda 3 denemede yanıt vermezse `uptime` etiketli bir issue açılır,
düzelince kendiliğinden kapanır.
