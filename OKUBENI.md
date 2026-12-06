# tiplig-veri

childocuftegg sitesindeki TıpLig sayfasının verisi (https://childocuftegg.netlify.app/kosem/tiplig/).
Site bu depoyu `/api/tiplig` fonksiyonuyla okur; buraya yapılan güncellemeler için sitede yayın gerekmez.

- `veri.json`: FPL resmî verisi (Classic 524522, H2H 1419876) + `panoramalar`, `rontgenler`, `karneler` listeleri. Tek satır JSON.
- `panorama/gwNN.webp`: haftalık panoramalar (1080 px WebP); `ceyrek-gwAA-BB.webp`: çeyrek karneleri.
- `rontgen/gwNN.webp`: deadline sonrası kadro röntgenleri.

Güncelleyen: fpl-haftalik ve tiplig-kadro-rontgeni skill'leri. Elle değiştirme.
