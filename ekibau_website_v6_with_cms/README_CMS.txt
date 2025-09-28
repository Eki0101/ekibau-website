
# EkiBau Website + CMS (Decap/Netlify CMS)

## Šta je uključeno
- `/admin/` (CMS panel)
  - `index.html` – učitava Decap CMS (Netlify CMS successor)
  - `config.yml` – konfiguracija kolekcija (edit HTML/CSS fajlova kroz "code" editor)
- `netlify.toml` – osnovna postavka za Netlify

## Kako pokrenuti CMS na Netlify
1. Gurni ovaj folder na GitHub kao repozitorij (npr. ekibau-site).
2. Na Netlify poveži taj GitHub repo (**New site from Git**).
3. U Netlify-u uključi **Identity** (Site settings → Identity → Enable).
4. U Identity → **Services** uključi **Git Gateway**.
5. Objavi sajt. CMS će biti na: `/admin`
   - Prvi put dodaj sebe kao korisnika preko Identity (Invite user) ili "Enable open registration".
6. Uloguj se na `/admin` i uređuj sadržaj (HTML/CSS) kroz code editor (commiti u Git repo).

## Napomena
- Ovo uređivanje je "code editor" unutar browsera (nije drag‑and‑drop kao Wix). 
- Za pravu vizualnu izmjenu razmisli o CloudCannon/Webflow/WordPress (Elementor).
