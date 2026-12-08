
# Procjena VM-a za statičnu web stranicu

## 1. Zahtjevi sustava

- Statična Next.js stranica
- Najviše 20 stranica
- 1,4 GB videa i 600 MB slika
- 100 korisnika dnevno
- Najviše 20 korisnika istovremeno
- Korisnici su u New Yorku
- Poslužitelj se nalazi u Milanu
- On-demand plaćanje
- Jedan VM bez CDN-a i load balancera

## 2. Procjena resursa

| Resurs | Streaming | YouTube embed |
|---|---|---|
| Disk | 3 GB + 2 GB + build ≈ 5 GB → 20 GB | 3 GB + 0,6 GB + build ≈ 4 GB → 20 GB |
| Vršna propusnost | 20 × 5 = 100 Mbit/s | 20 × 2 = 40 Mbit/s (procjena) |
| Mjesečni promet | 100 × 2 × 30 = 6000 GB (5590 GiB) | 100 × 0,6 × 30 = 1800 GB (1680 GiB) |
| vCPU | 1 ili shared-core | Shared-core |
| RAM | 1–2 GB | 1 GB |

Pretpostavila sam da svaki korisnik jednom pogleda sav 
sadržaj. Za YouTube embed pretpostavila sam brzinu 
učitavanja ostalog sadržaja od 2 Mbit/s po korisniku.

Odabrala sam disk od 20 GB kako bi ostalo dovoljno 
prostora za nadogradnje i logove.

Trajanje videa:
- 1,4 × 8000 = 11200 Mbit
- 11200 / 5 = 2240 s
- 2240 / 60 ≈ 37 minuta

Nije potreban jak procesor jer se radi o statičnoj 
stranici koja samo šalje gotove datoteke.

## 3. GCP

Postavke kalkulatora:
- Regija: Milano (europe-west8)
- OS: Debian
- Machine family: General Purpose
- Series: E2
- Provisioning model: Regular
- 730 sati mjesečno
- Balanced persistent disk: 20 GiB
- Bez popusta

| Tip VM-a | vCPU (shared) | RAM | Cijena s diskom |
|---|---|---|---|
| e2-micro | 2 (0,25 efektivno) | 1 GiB | $9,41 |
| e2-small | 2 (0,5 efektivno) | 2 GiB | $16,51 |
| e2-medium | 2 (1 efektivno) | 4 GiB | $30,69 |

Odabrala sam e2-small jer ima dovoljno RAM-a i 
odgovara AWS tipu t3.small. Manji tip na AWS-u nema 
dovoljnu baznu mrežnu propusnost, a veći tip nam nije 
potreban i skuplji je.

### Cijena VM-a i diska

- VM s diskom od 20 GiB: $16,51
- VM s diskom od 10 GiB: $15,35
- Disk: (16,51 - 15,35) × 2 = $2,32
- VM: 16,51 - 2,32 = $14,19

Cijene su približne zbog zaokruživanja.

### Standard i Premium tier

| Stavka | Standard | Premium |
|---|---|---|
| VM + disk | $16,51 | $16,51 |
| Odlazni promet (5590 GiB) | $458,15 | $625,14 |
| Ukupno | $474,66 | $641,65 |

Odabrala sam Standard tier jer je jeftiniji i dovoljan
za našu stranicu.

[GCP izračun](https://cloud.google.com/products/calculator?dl=CjhDaVEwTW1JeVpUQTRaUzAwTW1RMkxUUm1ZVE10T1dVMllpMDJNVGRrWWpBMFpXVTVNRFlRQVE9PRAIGiQ3NTdCMzQ1RC04MjZFLTQ3REMtOEEwNC05OTQyN0M3NjlBQTQ)

## 4. AWS

Postavke kalkulatora:
- Regija: Milano (eu-south-1)
- OS: Linux
- Instance type: t3.small
- 2 vCPU
- 2 GiB RAM-a
- Constant usage
- On-Demand
- 730 sati mjesečno
- EBS gp3: 20 GB

### Mrežna propusnost

| VM | Bazna propusnost | Vršna propusnost |
|---|---|---|
| t3.micro | 64 Mbit/s | 5 Gbit/s |
| t3.small | 128 Mbit/s | 5 Gbit/s |

Odabrala sam t3.small jer nam treba 100 Mbit/s,
a t3.micro ima samo 64 Mbit/s bazne propusnosti.
t3.small ima 128 Mbit/s, što je dovoljno.

Izvor:
https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html#gp_network

Cijena VM-a: 0,024 × 730 = $17,52

[AWS izračun](https://calculator.aws/#/estimate?id=26a69291721089cf556d763fd9c7e58ae5480776)

## 5. Usporedba cijena

Sve cijene su u USD mjesečno.

| Stavka | GCP | AWS |
|---|---|---|
| Tip VM-a | e2-small | t3.small |
| vCPU | 2 shared | 2 |
| RAM | 2 GiB | 2 GiB |
| VM | $14,19 | $17,52 |
| Disk | $2,32 | $1,85 |
| Promet - streaming | $458,15 | $540,00 |
| Promet - YouTube embed | $125,80 | $162,00 |
| Ukupno - streaming | $474,66 | $559,37 |
| Ukupno - YouTube embed | $142,31 | $181,37 |

Koristila sam cijene dobivene iz kalkulatora.
AWS kalkulator nije oduzeo 100 GB besplatnog prometa.

## 6. Pitanja

### 1. Koja je stavka najskuplja i što ako imamo 
1000 korisnika dnevno?

Najskuplji je odlazni promet. Na GCP-u je oko 32 puta,
a na AWS-u oko 31 put skuplji od samog VM-a.

1000 × 2 GB × 30 = 60000 GB mjesečno.

Ako imamo 200 istovremenih korisnika:
200 × 5 = 1000 Mbit/s.

Račun bi bio nekoliko tisuća dolara mjesečno.
U tom slučaju bolje bi bilo koristiti CDN ili YouTube.

### 2. Kako latencija utječe na korisnike?

Prema skripti latencija je oko 90–110 ms.
Nisam ju mogla izmjeriti jer je gcping.com ugašen.
![GCPing više nije dostupan](gcping.png)
Kod videa to nije veliki problem zbog bufferiranja,
ali može usporiti učitavanje stranice.

Preporučila bih regiju bližu New Yorku, npr. us-east4.
Europa ima smisla ako podaci moraju ostati u EU-u.

### 3. Što se mijenja s YouTube embedom?

Na GCP-u cijena pada s $474,66 na $142,31,
a na AWS-u s $559,37 na $181,37.

To je ušteda od oko 70% na GCP-u i 68% na AWS-u.
Možemo koristiti manji disk i manji VM ako ima
dovoljnu mrežnu propusnost.

Nedostatak je što imamo manju kontrolu nad videima,
reklamama, kolačićima i statistikom gledanja.

## Zaključak

GCP je jeftiniji u oba slučaja.
Najviše se isplati koristiti YouTube embed jer se
tako dosta smanjuju troškovi odlaznog prometa.
