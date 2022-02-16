## Ressursiplaneerija
# Süsteemikasutajad - Projektijuht / Töötaja / HR / Admin

  ### Funktsioonid
  * HR
    * Töötajate haldus
    * Puhkuste haldus
    * Kustutab töötaja
    * Oskuste haldus
  * Töötaja
    * Enda oskusete haldus
    * Enda sertifikaatite haldus
    * Enda puhkusete haldus 
  * Projektijuht
    * Näeb vabu ressursse
    * Broneerib ressursse
    * Vabastab ressursid
    * Loob projekti
    * Projekti ülevaade 
  * Admin
    * Haldab süsteemi kasutajaid

![Diagramm](https://user-images.githubusercontent.com/91615781/154233620-5299c480-ca00-454e-abbb-7da446519e4d.jpg)

CRUD - Create / read / update / delete

(UC) - Use Case diagram

- UC.1.22 - Vaba ressursi otsimine
- UC.1.23 - Ressursi broneerimine
- UC.1.24 - Ressursi vabastaine

-----

Kasutaja tegevus (Otsingusse sisestatavad andmed):
- Valib ressursi liigi
- Valib aja
- Staaž

Süsteemi reaktsioon (Otsingu tulemus):
 - Nimekiri töötajatest kes on sel ajal vaba

Töötaja ankeedi vaade programmis:
- Nimi: Jüri Juurikas
- Kood: 378504230056
- Osakond: 001
- Oskus: 


Töötaja ja osakonna info hoitakse lahus. (Lingitakse töötaja profiiliga)
- Osakond: Joonestajad
- Nimi: 001

Mitu mitmele suhe (sama aegselt mitu oskust nt. keevitaja ja raua lõikaja)
- Luuakse vahe tabel (töötaja oskused: Töötaja kood, oskuse kood)

![Untitled Diagram(1)](https://user-images.githubusercontent.com/63167163/154233284-0528f31f-684b-46c2-a22f-e3ac92107aa7.jpg)