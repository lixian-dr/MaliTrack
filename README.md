# MaliTrack Wakala

**Imetengenezwa na Innovista Prime** · WhatsApp 0692219480

Mfumo wa hesabu za **wakala wa miamala ya simu**. Unarekodi kuweka, kutoa, vocha, vifurushi na uhamisho wa float. Unafunga hesabu kila siku, unaweka daftari la madeni, na unatoa ripoti za kushiriki kwa WhatsApp, Excel au PDF.

App hii inapatikana kwa njia mbili:

| Njia | Inafanyaje kazi | Masasisho |
|---|---|---|
| **App ya wavuti (PWA)** | Fungua kiungo cha GitHub Pages kwenye Chrome, kisha bonyeza *Sakinisha app* | Yanaingia yenyewe |
| **APK ya Android** | Pakua `MaliTrack-Wakala.apk` kutoka **Releases** na uisakinishe | Pakua APK mpya na uisakinishe juu ya iliyopo |

---

## 1. Washa GitHub Pages (app ya wavuti)

1. Fungua repo, nenda **Settings → Pages**.
2. Kwenye **Source** chagua **Deploy from a branch**.
3. Branch: **main**, folda: **/ (root)**, kisha bonyeza **Save**.
4. Baada ya dakika 1–2 kiungo kitaonekana: `https://lixian-dr.github.io/MaliTrack/`
5. Fungua kiungo hicho kwenye Chrome ya simu. Bonyeza **Sakinisha app** kwenye Dashibodi, au menyu ⋮ → **Add to Home screen**.

## 2. Pata APK ya Android

Kila unapobadilisha kitu kwenye `main`, GitHub Actions inajenga APK yenyewe (dakika 5–8).

1. Nenda **Actions** uone kama ujenzi umekamilika (alama ya kijani ✓).
2. Nenda **Releases** (upande wa kulia wa ukurasa wa repo), kisha pakua **MaliTrack-Wakala.apk**.
3. Kwenye simu, ruhusu *Install unknown apps* kwa Chrome au Files, kisha sakinisha.

Unaweza kuanzisha ujenzi mwenyewe pia: **Actions → Jenga APK ya Android → Run workflow**.

## Data yako

- Data inahifadhiwa **kwenye simu yenyewe**, haipelekwi popote.
- PWA na APK ni app mbili tofauti, na kila moja ina data yake.
- **Pakua nakala mara kwa mara**: *Wasifu Wangu → Pakua nakala*. Ukibadilisha simu, tumia *Rudisha kutoka nakala*.
- Kabla ya kusasisha APK, pakua nakala kwanza.
- APK za kabla ya v1.4.5 zilikuwa na saini tofauti. Kama una mojawapo, pakua nakala, futa app ya zamani, sakinisha mpya, kisha rudisha nakala. Hili ni la mara moja tu.

## Kubadilisha app

Faili kuu ni `index.html`. Ukibadilisha toleo, badilisha pia `CACHE` ndani ya `sw.js` (mfano `malitrack-v1.3.1`), ili simu zipokee toleo jipya.

## Faili

```
index.html                     App yenyewe
manifest.webmanifest, sw.js    Usakinishaji wa PWA na kufanya kazi bila intaneti
icons/                         Icon za PWA
assets/                        Icon na splash za Android
package.json, capacitor.config.json   Mipangilio ya Capacitor (Android)
.github/workflows/android.yml  Ujenzi wa APK
.github/signing/               Ufunguo wa kusaini APK
```

> **Kuhusu ufunguo wa kusaini:** `.github/signing/debug.keystore.b64` unaruhusu kila APK mpya isakinishwe juu ya ile ya zamani bila kufuta data. Repo ikiwa ya umma (public), mtu yeyote anaweza kuuona. Kwa hiyo sakinisha APK kutoka **Releases za repo hii tu**. Kabla ya kuiweka app kwenye Play Store, tengeneza ufunguo wa siri (release keystore).

---

© 2027 Innovista Prime. Haki zote zimehifadhiwa.
