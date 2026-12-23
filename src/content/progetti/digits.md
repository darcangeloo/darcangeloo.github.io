---
nome: "Riconoscimento cifre"
sintesi: "Disegna una cifra e un modello di machine learning prova a indovinarla."
metrica: "8x8 pixel · dataset digits"
tag: ["scikit-learn", "SVM", "FastAPI"]
aggiornato: 2026-12-23
noindex: true
ordine: 5
---

## Cosa fa

Un modello SVM allenato sul dataset digits di scikit-learn riconosce una cifra scritta a mano da 0 a 9. Non vede il disegno intero: il browser lo riduce a 8x8 pixel, 64 numeri da 0 a 16, e manda solo quelli.

## Provalo

[Disegna una cifra](/demo/digits/)

La previsione arriva da un server di casa, quindi può essere spento o lento, e il modello può sbagliare. Dopo ogni previsione puoi dirgli se ha indovinato. I disegni vengono salvati in forma anonima per misurare il modello.
