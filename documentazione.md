tutta la documentazione sul backend

principio base:
in questo progetto si sfrutta la prpagazione delle onde eletromagnetiche in ambienti indoor.
le frequenze operazionali del wifi ad oggi sono 2.4Ghz e 5Ghz e le rispettive lunghezze d'onda (12,5 cm e 6cm), poiché esse sono nel ordine di grandezza del corpo umano (ex espansione respiratoria 1 a 4cm) e il corpo interagisce con esse tramite 4 principi:

riflessione speculare su superfici piatte, diffrazione attorno ai bordi, trasmissione parziale attraverso i tessuti, e scattering diffuso su superfici irregolari.

In un ambiente interno, il segnale non raggiunge il ricevitore attraverso un unico percorso diretto: si propaga simultaneamente attraverso decine di cammini multipli (multipath), ognuno prodotto da riflessioni, difrazioni e scattering su pareti, mobili, pavimenti e corpi umani. Il ricevitore somma vettorialmente tutte queste repliche, ciascuna con la propria ampiezza attenuata e il proprio ritardo di fase. Formalmente, la risposta impulsiva del canale assume la forma:

```
h(τ) = Σ_k  α_k · δ(τ − τ_k) · e^(jφ_k)
```

dove `α_k`, `τ_k` e `φ_k` sono rispettivamente ampiezza, ritardo e fase del k-esimo percorso.
il multi path è la fonte primaria di informazione nel WiFi sensing, quindi il movimento di variazione di un corpo va a rifplettersi (anche se di pochi millimetri) modifica la struttura di h(t) con un valore misuabile tramite la fase.



Lo standard WiFi moderno utilizza la tecnica OFDM (Orthogonal Frequency Division Multiplexing), che suddivide il canale da 20 MHz in N sottoportanti ortogonali, ciascuna con spaziatura `Δf = 312.5 kHz`. Per ogni sottoportante i, lo stato del canale è descritto dal numero complesso:

```
H_i = |H_i| · e^(j∠H_i)
```

Il benchmark SenseFi (Yang et al., 2023) rappresenta il primo studio sistematico e open-source che confronta le principali architetture di deep learning applicate al dato CSI. L'obiettivo dichiarato è colmare un gap critico: nella computer vision e nel NLP esistono benchmark consolidati che permettono confronti equi tra modelli; nel WiFi sensing fino al 2022 mancava uno strumento equivalente. SenseFi introduce quattro dataset — UT-HAR, Widar, NTU-Fi HAR e NTU-Fi Human-ID — raccolti su piattaforme hardware diverse (Intel 5300 NIC e Atheros CSI Tool), e valuta sistematicamente MLP, CNN, varianti di RNN, trasformatori e architetture ibride su tre strategie di apprendimento: supervised, transfer e unsupervised learning.



Il sistema RuView realizza una rete mesh di microcontrollori ESP32, dove nodi periferici economici si occupano della raccolta e del pre-processing del segnale CSI, e un nodo centrale più potente esegue l'inferenza neurale. Questa separazione dei ruoli è una scelta architetturale precisa: distribuisce il carico computazionale, riduce la latenza di end-to-end e mantiene l'elaborazione interamente on-premise.


I nodi periferici operano esclusivamente a 2.4 GHz con modulazione OFDM su canali da 20 MHz, estraendo nativamente vettori CSI di 56 sottoportanti spaziate di 312.5 kHz, ciascuna descritta come numero complesso (ampiezza e fase).

Il nodo centrale monta l'MCU Xtensa dual-core LX7 a 32 bit con estensioni vettoriali SIMD per l'accelerazione hardware di operazioni matriciali e DSP. La memoria interna da 512 KB SRAM è sufficiente grazie all'architettura neurale quantizzata RuVector: l'intero modello occupa soli 55 KB (28 KB per il Transformer backbone, 25 KB per la projection head, 2 KB per i MicroLoRA adapter). Il campionamento delle matrici CSI avviene a 100 Hz per link attivo.

Il meccanismo **MicroLoRA** merita una descrizione approfondita. Invece di richiedere il retraining completo dei 55.000 parametri del modello ogni volta che l'ambiente cambia, il sistema mantiene in RAM un sotto-vettore adattivo di soli 1.800 parametri specifici per stanza. Quando un mobile viene spostato e la geometria del multipath cambia, il sistema aggiorna esclusivamente questi adapter, riducendo del 93% i requisiti di campionamento dati locali.


Le onde WiFi penetrano materiali da costruzione standard con attenuazioni gestibili: cartongesso < 1 dB, mattone pieno da 15 cm circa 6–10 dB. Tuttavia esistono barriere che rendono il sensing attraverso di esse fisicamente impossibile.

Una parete di calcestruzzo armato da 20 cm può causare un'attenuazione fino a 55 dB. Considerando che la potenza trasmessa da un ESP32-S3 è circa 15–20 dBm e la sensibilità del ricevitore è circa −90 dBm, il link budget residuo è insufficiente per estrarre le variazioni di fase nell'ordine dei millirad necessarie al monitoraggio vitale. Le reti elettrosaldate e le lamine metalliche agiscono da gabbia di Faraday (attenuazione > 30 dB), rendendo il sensing attraverso tali strutture categoricamente impossibile.


Il rilevamento del battito cardiaco è il caso d'uso più fragile del sistema. Il segnale cardiaco ha un'ampiezza di fase di soli 5–50 mrad: una persona che gesticola parlando o si sposta produce perturbazioni di fase centinaia di volte superiori, che sommergono completamente il segnale di interesse. La stazionarietà completa del soggetto è praticamente un prerequisito, e anche in questa condizione è necessaria una linea di vista ragionevolmente libera tra i nodi e il torace.

Il benchmark SenseFi quantifica questo problema in modo esplicito: le reti ResNet profonde su Widar — un dataset multi-ambiente — raggiungono il 100% di accuratezza in training e meno del 20% in testing, ovvero imparano l'ambiente specifico ma non l'attività umana.


Un singolo link con 56 subcarrier può distinguere al massimo 3–5 persone in modo affidabile. La mesh multi-nodo mitiga ma non risolve completamente il problema per crowd counting superiore a 5 persone.



fonti:

- Yang et al. (2023), *SenseFi*, arXiv:2207.07859v3
- IEEE Std 802.11bf-2025
- RuView: (https://github.com/ruvnet/RuView)
- SenseFi benchmark: (https://github.com/xyanchen/WiFi-CSI-Sensing-Benchmark)