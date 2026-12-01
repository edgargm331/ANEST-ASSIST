# Anest Assist v1.0 — Anestesiología (México)

App PWA determinística 100% offline para guardias de Anestesiología en México, construida sobre el núcleo Resident Assist (tema Base44 oscuro/claro, móvil 390 px, NOM-004-SSA3-2012, NOM-006-SSA3-2011, LFPDPPP y RIS Art. 29–30).

- **Ruta de publicación:** `apps/anest/`
- **Service Worker `CACHE_NAME`:** `"anest-assist-v1"`
- **Prefijo `localStorage`:** `anest_` (totalmente aislado de `tyo_`)
- **Puente IA (`worker specialty`):** `"anest"` (agregar la URL publicada a `ALLOWED_ORIGINS` del puente Cloudflare; **nunca** subir archivos del puente a este repo).

## Contenido incluido en `apps/anest/`
1. **Pestaña 1 — Motor Anestésico (8 calculadoras):** Pesos clínicos (TBW/IBW/ABW/LBW) + dosis de inducción/BNM, Bombas TIVA/vasoactivos bidireccionales, Anestésicos locales + Intralipid 20% (LAST), Predictores VAD + STOP-BANG, Riesgo ASA/Lee RCRI/Apfel/Caprini, Ventilación protectora (PBW/Vt/PEEP/ΔP/FGF), Líquidos perioperatorios + EBV/ABL, Reversión BNM (TOF/Sugammadex/Neostigmina) + Ventanas ASRA anticoagulantes neuroaxiales.
2. **Pestaña 2 — Crisis en Quirófano y UCPA (8 herramientas + cronómetro):** VAD/CICO (ASA/DAS), Hipertermia Maligna (Dantroleno 2.5 mg/kg), LAST (Intralipid 20%), Anafilaxia/Laringoespasmo/Broncoespasmo, Hipotensión/Bradicardia/Paro perioperatorio, Bloqueo neuroaxial/Raquia alta/CPPD, Analgesia multimodal + Equianalgesia opioide (MME), UCPA Aldrete modificado + Bromage.
3. **Pestaña 3 — 8 Protocolos NOM-006/ASA + Receta Art. 29–30 RIS (PDF offline):** Con candados de alergia, TFG (CKD-EPI 2021), anticoagulación neuroaxial, embarazo/lactancia y separación automática de controlados Grupo II/III con cantidad en letra (y advertencia Grupo I COFEPRIS).
4. **Pestaña 4 — 8 Notas NOM-004-SSA3-2012 y NOM-006-SSA3-2011:** Dictado `es-MX`, frases rápidas, glosario anestesiológico mexicano, detector local PII (LFPDPPP) con lista blanca clínica, Pulir con IA (Antes/Después) y exportación PDF.
5. **Pestaña 5 — Guardia y Diagnóstico:** Labs preoperatorios / gasometría crítica (Winter, Anion Gap, Kirby, K+, plaquetas/INR neuroaxial), Vision IA (ECG/Gaso/Monitor/Rx tórax), Ficha multi-paciente + Entrega SBAR con iniciales, Historial con Fin de guardia, Rol de guardias con `.ics` y **45 pruebas determinísticas** integradas.

## Instrucciones de publicación (GitHub + Cloudflare Static Worker)
1. Sube únicamente el contenido de `apps/anest/` al repositorio de publicación de Anest Assist (sin `wrangler.toml`, `index.js` ni `package.json` del puente).
2. Agrega la URL pública de Anest Assist en la variable `ALLOWED_ORIGINS` del puente de IA (`tyoassist-v29`).
3. Antes de usarla con pacientes reales, un médico adscrito de Anestesiología debe revisar y firmar `ANEST-VALIDAR.md`.
