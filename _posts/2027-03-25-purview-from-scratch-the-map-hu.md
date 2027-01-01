---
title: "Microsoft Purview a nulláról: mi van benne, és hol kezdd?"
description: >-
  A Purview egy név, mögötte sok termékkel. Ez a cikk öt feladatba rendezi őket, megmutatja, mit kapsz E3-mal és E5-tel,
  és azt is, mit hagyhatsz ki az elején.
date: 2027-03-25 09:00:00 +0100
categories: [Data Security, Purview from scratch]
tags: [microsoft purview, information protection, dlp, insider risk management, licensing, getting started]
lang: hu
image:
  path: /assets/img/posts/purview-from-scratch/cover-part-1-hu.webp
  alt: "Microsoft Purview a nulláról, 1. rész: mi van benne, és hol kezdd?"
---
*Ez a cikk [angolul](/posts/purview-from-scratch-the-map/) is olvasható. Egy tízrészes sorozat első része, a folytatás angolul jelenik meg.*

Amikor először megnyitod a Microsoft Purview portált, néhány kártya fogad: Information Protection, Data Loss Prevention,
Insider Risk Management. A **View all solutions** mögött pedig még sok más van: Audit, eDiscovery, DSPM és társaik. Mindegyik külön termék, saját beállításokkal,
szerepkörökkel és dokumentációval. Nehéz kitalálni, melyikkel érdemes kezdeni.

Ez a sorozat a nulláról indul, és lépésről lépésre felépít egy kis labot. Minden rész hozzátesz egy darabot, és olyasmivel
zárul, amit magad is ellenőrizhetsz. Ebben az első részben még nincs lab. Ez a térkép, amellyel a másik kilenc rész is
érthető lesz.

## A Purview öt feladat

Nekem könnyebb, ha egy pillanatra elfelejtem a termékneveket, és a feladatokat nézem. Mindegyik egy kérdésre válaszol.

| Feladat | A kérdés | Purview-megoldások |
|---|---|---|
| **Ismerd meg** | Milyen érzékeny adatunk van, és hol? | Classifiers, data explorer, DSPM |
| **Címkézd és védd** | Hogyan jelöljük meg, és ki nyithatja meg? | Information Protection (érzékenységi címkék) |
| **Előzd meg** | Hogyan akadályozzuk meg, hogy kikerüljön? | Data Loss Prevention |
| **Figyeld** | Mi történt, és kire kell odafigyelni? | Audit, activity explorer, Insider Risk Management |
| **Őrizd meg vagy töröld** | Meddig van rá szükség? | Data Lifecycle Management, Records Management, eDiscovery |

{% include screenshot.html src="/assets/img/posts/purview-from-scratch/part-1/map-five-jobs-hu.webp" alt="A Microsoft Purview térképe: ismerd meg, címkézd és védd, előzd meg, figyeld, őrizd meg vagy töröld" caption="Öt feladat, és a mögöttük álló Purview-megoldások" %}

A sorozat az első négy feladatról szól. Az ötödik ugyanilyen fontos, de más a közönsége, általában a jogi és az
iratkezelési terület, és kétszer ilyen hosszú lenne vele a sorozat.

## Két építőelem, amelyre minden épül

Két dolog szinte minden Purview-megoldásban előkerül. Ha ezeket érted, a többi sokkal könnyebb.

**Az osztályozók (classifiers)** felismerik a tartalmat. A leggyakoribb a *sensitive information type* (SIT): egy minta, amely
megtalálja például az IBAN-t, a bankkártyaszámot vagy az adóazonosítót. Nem kell termékenként külön beállítani. Ha
létrehozol egy SIT-et, azt a DLP, az auto-labeling és az Insider Risk Management is használhatja.

**Az érzékenységi címkék (sensitivity labels)** megjelölik a tartalmat. Egy címke, például a *Confidential*, magában a fájlban
tárolódik, és vele együtt utazik. A DLP reagálhat rá, a Copilot figyelembe veszi, az Audit pedig rögzíti, ha valaki
megváltoztatja.

Ebből adódik a sorozat sorrendje is: először megtanítjuk a Purview-nak, hogy felismerje az adatainkat (3. rész), aztán
megjelöljük őket (4. és 5. rész), végül szabályokat építünk rájuk (6. és 7. rész). DLP-szabályt már az első napon is
létrehozhatsz, de ha később lesznek címkéid, újra kell építened.

## Mit kapsz E3-mal, és mihez kell E5?

Ezen múlik, hogy a sorozat melyik részeit tudod a saját tenantodban is végigcsinálni.

| Képesség | Microsoft 365 E3 | Microsoft 365 E5 |
|---|---|---|
| Érzékenységi címke kézzel | Igen | Igen |
| Automatikus címkézés (Office-alkalmazások és szolgáltatásoldal) | Nem | Igen |
| Alapértelmezett címke SharePoint-könyvtárhoz | Nem | Igen |
| DLP az Exchange-hez, a SharePointhoz és a OneDrive-hoz | Igen | Igen |
| DLP a Teams-csevegésekhez és csatornaüzenetekhez | Nem | Igen |
| Endpoint DLP (Windows- és macOS-eszközök) | Nem | Igen |
| Activity explorer és data explorer | Csak összesített számok a data explorerben | Igen |
| Insider Risk Management, Adaptive Protection | Nem | Igen |
| Auditnapló | 180 nap | Egy év az Entra ID-, Exchange- és SharePoint-tevékenységekhez |

A Business Premium is tartalmazza a kézi címkézést, valamint az Exchange, a SharePoint és a OneDrive DLP-jét. Ha E3-atok van,
nem kell mindenkit E5-re átvinni: a *Microsoft Purview Suite* kiegészítő (korábbi nevén Microsoft 365 E5 Compliance)
ugyanezeket a Purview-funkciókat adja.

> A licencelés gyorsabban változik, mint a technológia. Bevezetés előtt nézd meg a
> [Microsoft Purview szolgáltatásleírását](https://learn.microsoft.com/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description).
> Ellenőrizve: 2027 januárjában.
{: .prompt-info }

## Ötperces séta a portálon

Mindent a [purview.microsoft.com](https://purview.microsoft.com) címen találsz. A 2. rész előtt négy helyet érdemes megismerni:

- **Solutions** a bal oldali menüben: a termékek teljes listája. A kezdőlapon ezeknek csak egy része látszik kártyaként.
- **Settings**: a portál egészére és az egyes megoldásokra vonatkozó beállítások. Az eszközök bevonása (device onboarding) és
  sok DLP-beállítás itt van, nem magában a megoldásban.
- **Settings → Roles and scopes → Role groups**: ki mit tehet. A Purview-nak az Entra-szerepkörök mellett saját
  szerepkörcsoportjai is vannak.
- **Trials and recommendations** a kezdőlapon: innen indíthatsz próbaidőszakot.

{% include screenshot.html src="/assets/img/posts/purview-from-scratch/part-1/portal-home.webp" alt="A Microsoft Purview portál kezdőlapja a megoldások kártyáival és a bal oldali menüvel" caption="A Purview portál: Solutions, Settings és a megoldások kártyái" %}

Ha egy megoldás hiányzik, annak általában két oka lehet: a fiókodnak nincs meg a szerepköre, vagy a tenantnak nincs meg a
licence. Amit nem használhatsz, azt a portál egyszerűen nem mutatja, ezért először ezt a kettőt ellenőrizd.

## Mit hagyhatsz ki egyelőre?

Van, ami ebben a sorozatban később sem kerül elő, és van, ami igen. Mindegyiknél jelzem.

**Data governance.** A Purview-ban az adatcsapatoknak szánt katalógus is van: a Unified Catalog és a régebbi, klasszikus
data governance funkciók. Sok bevezető anyag még mindig az egyik fő pillérként mutatja be. A Microsoft 2026 novemberében
bejelentette a kivezetését. Új fiók már nem hozható létre, a meglévő funkciók 2027. november 12-ig karbantartási módban
maradnak, a szerepüket pedig a Microsoft Fabric veszi át. **A Purview adatbiztonsági és megfelelőségi részét ez nem érinti.**
Ha most kezded, a katalógust hagyd ki. Ez a sorozat nem foglalkozik vele.

**Security Copilot és az agentek.** Hasznosak, de a többi megoldás jelzéseit foglalják össze. Címkék és szabályok nélkül nincs
sok összefoglalnivaló. Ebben a sorozatban ezek sem szerepelnek. Ha az alapok már megvannak, olvasd el a
[From Signals to Storyline](/posts/from-signals-to-storyline/) című cikkemet (angolul): abban egy incidenst vizsgálok ki velük.

**DSPM, a 10. részig.** A Data Security Posture Management azt mutatja meg, mennyire védettek az adataid, ezért akkor mond
többet, ha már vannak címkék és szabályok. Az utolsó részben nyitjuk meg. Ha előbb is belenéznél, figyelj a változatra: a
portálon még ott van a régebbi *DSPM for AI (classic)*, a Microsoft Learn pedig egy *DSPM (classic)* változatot is leír. Az
aktuális neve egyszerűen *DSPM*.

## Három dolog, amire jó előre felkészülni

**A Purview lassú, és ez normális.** Egy új címke akár 24 óra múlva jelenik meg az alkalmazásokban. A data explorer számai
akár hét napot is késhetnek, SharePoint-fájloknál akár tizennégyet. Ha valami tíz perc után nem működik, attól még nem
biztos, hogy elromlott. A várakozási időt minden részben megírom.

**Kezdd szimulációval.** A DLP és az auto-labeling is futtatható úgy, hogy semmihez nem nyúl hozzá. Mindig így fogjuk csinálni.

**A technológia a kisebbik fele.** A Purview le tud tiltani egy fájlt, de azt nem tudja eldönteni, mit jelent a cégednél a
„bizalmas”. Az első címke létrehozása előtt kérdezd meg azokat, akikhez az adat tartozik.

## Mi kell hozzá, ha velem tartanál?

Egy teszttenant E5-funkciókkal, és soha ne az éles tenantod. Ha a szervezetednek Microsoft 365 E3-a van, vagy Office 365 E3-a
Enterprise Mobility + Security E3-mal együtt, elindíthatod a
[Microsoft Purview Suite próbaidőszakát](https://learn.microsoft.com/purview/purview-trial): 25 licenc, 90 napra. A 7. részhez
egy Windows 11-es eszköz is kell, erre egy virtuális gép is megfelel.

## Hogyan tovább?

A 2. részben felépítjük a labot: három SharePoint-webhely, néhány tesztfelhasználó, kitalált adatokat tartalmazó fájlok és egy
olyan adminfiók, amely nem globális rendszergazda. Ha az alapokat már ismered, és a haladó témák érdekelnek, nézd meg inkább
az [AI-Ready Data Security sorozatot](/posts/the-new-threat-model-of-the-ai-era/) (angolul).

## További olvasnivaló (angolul)

- [Where to start with Microsoft Purview](https://learn.microsoft.com/purview/purview-where-to-start)
- [Learn about the Microsoft Purview portal](https://learn.microsoft.com/purview/purview-portal)
- [Permissions in the Microsoft Purview portal](https://learn.microsoft.com/purview/purview-permissions)
- [Data governance roles and permissions](https://learn.microsoft.com/purview/data-governance-roles-permissions), benne a
  kivezetésről szóló megjegyzéssel

> A Microsoft dokumentációjával összevetve 2027 januárjában. A nevek, a licencelés és az elérhetőség változik, és a te
> tenantodban is eltérhet.
{: .prompt-warning }
