# Piekarnia Złoty Kłos

Strona wizytówka rzemieślniczej piekarni i cukierni. Projekt portfolio pokazujący możliwości tworzenia stron firmowych.

## Styl

- **Paleta:** ciepły krem (#faf3e4), pszeniczne złoto (#c79a3e), brąz pieczywa (#6b4423), głęboka czerwień (#9c3b2e)
- **Fonty:** Bitter (slab serif, nagłówki) + Mulish (body)
- **Klimat:** rustykalny, ciepły, rzemieślniczy — zboże, zakwas, drewno

## Sekcje

1. Nawigacja (fixed, CTA "Zamów")
2. Hero (zdjęcie chleba, hasło o zakwasie)
3. O piekarni (tradycja, zakwas, statystyki)
4. Oferta z cenami (chleby, bułki, słodkie wypieki, ciasta na zamówienie)
5. Galeria z lightboxem
6. Opinie klientów
7. Gdzie kupić / godziny / dostawa
8. Formularz zamówień
9. Kontakt + mapa OSM
10. Stopka z creditem

## Stack

- **Astro 5** + **Tailwind CSS 4** (przez `@tailwindcss/vite`)
- Treści po polsku, ceny w zł
- Reveal przy scrollu (IntersectionObserver), mikrointerakcje

## Komendy

```bash
npm install
npm run dev      # serwer deweloperski
npm run build    # build produkcyjny → dist/
npm run preview  # podgląd builda
```

## Hosting

Projekt hostowany na Vercel. Deploy: `vercel deploy --prod --yes`.
