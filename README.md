# Agri-Sales CRM

System CRM dla sprzedaży rolniczej - Progressive Web App

## Instalacja i Uruchomienie

### 1. Zainstaluj zależności
```bash
npm install
```

### 2. Uruchom aplikację lokalnie
```bash
npm run dev
```

Aplikacja będzie dostępna pod adresem: http://localhost:5173

### 3. Build dla produkcji
```bash
npm run build
```

Pliki produkcyjne znajdą się w folderze `dist/`

## Deployment

### Netlify (Polecane - najszybsze)

1. Zainstaluj Netlify CLI:
```bash
npm install -g netlify-cli
```

2. Zbuduj aplikację:
```bash
npm run build
```

3. Deploy:
```bash
netlify deploy --prod --dir=dist
```

### Vercel

1. Zainstaluj Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel --prod
```

### GitHub Pages

1. Dodaj do `vite.config.ts`:
```typescript
export default defineConfig({
  base: '/nazwa-repo/',
  // ... reszta konfiguracji
})
```

2. Build i deploy:
```bash
npm run build
git add dist -f
git commit -m "Deploy"
git subtree push --prefix dist origin gh-pages
```

## Instalacja PWA na iPhone

1. Otwórz aplikację w Safari
2. Kliknij ikonę "Udostępnij" (kwadrat ze strzałką)
3. Wybierz "Dodaj do ekranu głównego"
4. Aplikacja pojawi się jako ikona na ekranie głównym!

## Funkcjonalności

- ✅ Dashboard z KPI i aktywnościami
- ✅ Zarządzanie klientami
- ✅ Aktywności (Wizyty, Telefony, Email, Oferty)
- ✅ Pipeline Sprzedaży (Drag & Drop)
- ✅ Segmentacja klientów (A/B/C)
- ✅ Geokodowanie adresów
- ✅ Nawigacja Google Maps
- ✅ Persystencja danych (localStorage)
- ✅ Responsywny design (mobile-first)
- ✅ Progressive Web App (działa offline)
- 🚧 Import CSV (w trakcie)
- 🚧 Kalendarz
- 🚧 Mapa (Leaflet)
- 🚧 Raporty (Recharts)

## Technologie

- React 18 + TypeScript
- Vite
- Tailwind CSS
- React Router
- localStorage API
- Nominatim (Geocoding)
- PWA (Service Worker)

## Struktura Projektu

```
src/
├── components/      # Komponenty UI
├── pages/          # Strony aplikacji
├── types/          # Definicje TypeScript
├── utils/          # Utilities (storage, geocoding)
├── App.tsx         # Główny komponent
└── main.tsx        # Entry point
```

## Licencja

MIT
