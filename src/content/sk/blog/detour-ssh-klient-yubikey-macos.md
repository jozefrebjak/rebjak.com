---
title: 'Skúšam Detour namiesto Termiusu, aj s YubiKey'
description: 'Po rokoch s Termiusom skúšam open-source SSH klienta Detour. Na prihlasovanie cez YubiKey na Macu som si spravil ssh-touch-agent a do Detouru som poslal dve opravy.'
pubDate: 2027-01-01T12:00:00
tags: ['macos', 'ssh', 'yubikey', 'fido2', 'detour', 'open-source', 'security']
draft: false
lang: sk
---

Termius používam v práci roky a nemám s ním zlú skúsenosť. Údaje podľa [dokumentácie](https://docs.termius.com/security/encryption-overview) šifruje end-to-end. S nástupom AI však čítam o únikoch dát čoraz častejšie a trápi ma, že neviem, kde moje prihlasovacie údaje v skutočnosti sú. Chcem si to miesto vybrať sám a vidieť kód, ktorý s údajmi pracuje.

Kolega z práce testuje [Detour](https://detourssh.com) a odporučil ho aj mne. Je to open-source SSH klient pod licenciou AGPL-3.0. Otvorený kód sám osebe neznamená, že je appka bezpečná. Môžem si ho však pozrieť, a keď niečo nefunguje, skúsiť to opraviť.

Na servery sa prihlasujem cez YubiKey. Aby mi to v Detoure na Macu fungovalo, spravil som si malý nástroj **ssh-touch-agent** a do Detouru som poslal dve opravy.

## Prvé dojmy z Detouru

Skúšam verziu 0.7.3 na macOS. Detour funguje aj na Windowse, Linuxe a iOS, na Androide je zatiaľ v bete.

<a href="/images/blog/detour-hosts.webp" data-lightbox>
  <img src="/images/blog/detour-hosts.webp" alt="Detour so zoznamom serverov v skupinách Production a Staging, ukážkové dáta" width="2200" height="1200" loading="lazy" style="display: block; width: 100%; height: auto; margin: 2rem 0; border-radius: 12px; cursor: zoom-in;" />
</a>

Páči sa mi, že nepotrebuje účet. Údaje šifruje end-to-end a synchronizuje ich cez Git repozitár alebo zdieľaný priečinok, ktorý si vyberiem. Rovnako fungujú aj tímy. Pri každom serveri, kľúči alebo snippete sa dá nastaviť, kto má k nemu prístup.

<a href="/images/blog/detour-terminal.webp" data-lightbox>
  <img src="/images/blog/detour-terminal.webp" alt="Terminál v Detoure po prihlásení na Ubuntu server s výstupom príkazov uptime a df, ukážkové dáta" width="2200" height="1200" loading="lazy" style="display: block; width: 100%; height: auto; margin: 2rem 0; border-radius: 12px; cursor: zoom-in;" />
</a>

Chýba mi natívna podpora FIDO2 kľúčov. Termius [ju má](https://docs.termius.com/keychain/ssh-keys-and-certificates) aj s výzvou na dotyk. Detour je mladý projekt, repozitár vznikol v októbri 2026, takže som nečakal, že v ňom bude všetko.

## YubiKey na Macu

Používam kľúče typu `ed25519-sk`. Súkromný kľúč je viazaný na YubiKey a nedá sa z neho skopírovať. Samotný súbor na disku na prihlásenie nestačí, preto sa YubiKey nechcem vzdať ani pri skúšaní nového klienta.

Detour `-sk` kľúče importovať nevie, ale vie použiť ssh-agent. Na Macu som pritom narazil na dva problémy:

- ssh-agent z macOS nevie hardvérovými kľúčmi podpisovať,
- nič neukáže, že kľúč čaká na dotyk, takže YubiKey bliká a appka vyzerá zaseknutá.

Prvý rieši agent z OpenSSH, ktoré sa dá nainštalovať cez Homebrew. Na druhý som potreboval niečo vlastné.

## ssh-touch-agent

Nástroj po prihlásení do macOS spustí agenta z Homebrew a načíta kľúče, ktoré si vyberiem. Keď niektorý z nich čaká na dotyk, ukáže výzvu na celú obrazovku. Ak kľúč vyžaduje PIN, najprv si ho vypýta.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 1rem; max-width: 680px; margin: 2rem auto; align-items: start;">
  <a href="/images/blog/ssh-touch-agent-touch-sk.webp" data-lightbox>
    <img src="/images/blog/ssh-touch-agent-touch-sk.webp" alt="Výzva ssh-touch-agent: Dotknite sa kľúča" width="800" height="1036" loading="lazy" style="display: block; width: 100%; height: auto; border-radius: 9% / 7%; cursor: zoom-in;" />
  </a>
  <a href="/images/blog/ssh-touch-agent-pin-sk.webp" data-lightbox>
    <img src="/images/blog/ssh-touch-agent-pin-sk.webp" alt="Výzva ssh-touch-agent: Zadajte PIN kľúča" width="800" height="1084" loading="lazy" style="display: block; width: 100%; height: auto; border-radius: 9% / 7%; cursor: zoom-in;" />
  </a>
</div>

Výzva slúži aj ako kontrola. Keď sa objaví a ja sa nikam nepripájam, o podpis žiada niečo iné a kľúča sa nedotknem.

Podpisuje stále OpenSSH a samotný kľúč. Nástroj len spúšťa agenta, načítava kľúče a zobrazuje výzvy, takže funguje aj v iných appkách, ktoré používajú ssh-agent.

Inštalácia:

```bash
brew install openssh
git clone https://github.com/jozefrebjak/ssh-touch-agent.git
cd ssh-touch-agent
bin/ssh-touch-agent install
```

Potom stačí pridať kľúč a vyskúšať podpis:

```bash
ssh-touch-agent add ~/.ssh/id_ed25519_sk
ssh-touch-agent test
```

Ak terminál príkaz nenájde, treba pridať `~/.local/bin` do `PATH`. V Detoure potom pri serveri vyberiem prihlásenie cez ssh-agent.

Má to aj nevýhody. Tohto agenta začnú používať všetky appky, ktoré po inštalácii otvorím, takže doň musím pridať aj ostatné kľúče. Aktualizácie macOS ho nezahŕňajú, preto treba pravidelne spúšťať `brew upgrade openssh`.

## Dva YubiKey

Mám dva YubiKey, hlavný a záložný. Verejné kľúče oboch sú na serveroch, aby som sa tam dostal, aj keď hlavný stratím alebo sa pokazí.

V Termiuse používam len hlavný. Keď chcem ísť cez záložný, pripájam sa ručne cez `ssh` v termináli a kľúč zadám v príkaze. Trápi ma to už dlhšie.

Cez agenta by to malo byť jednoduchšie, lebo v ňom môžu byť oba kľúče naraz. Keď však prvý YubiKey v poradí nebol zapojený, Detour skončil na „Agent failure“ a druhý už neskúsil. `ssh` s tým istým agentom pokračuje ďalším kľúčom. Kým oprava nie je v Detoure, pomôže načítať iba kľúč, ktorý mám práve pri sebe.

## Čo som poslal do Detouru

Problém s dvoma kľúčmi som nahlásil v [issue #38](https://github.com/INotSleep/Detour/issues/38) a opravu som poslal v [PR #39](https://github.com/INotSleep/Detour/pull/39). Keď jeden kľúč nevie podpísať, Detour skúsi ďalší.

Druhá oprava s YubiKey nesúvisí. SSH spojenia som zvyknutý ukončovať cez Ctrl+D, ale tab v Detoure často ostal otvorený, aj keď posledný príkaz prebehol v poriadku. OpenSSH posiela návratový kód až po konci výstupu a Detour v tej chvíli už prestal čítať. Opísal som to v [issue #40](https://github.com/INotSleep/Detour/issues/40) a opravu som poslal v [PR #41](https://github.com/INotSleep/Detour/pull/41).

Po neúspešnom príkaze ostáva tab otvorený zámerne. V issue #40 sa preto pýtam, či by sa nemohol zavrieť aj vtedy.

Obe opravy vznikli s pomocou AI a v Detoure som ich vyskúšal sám. Teraz čakajú na autora. V [diskusii #42](https://github.com/INotSleep/Detour/discussions/42) som sa autora ešte spýtal, či by v Detoure chcel natívnu podporu FIDO2, a ponúkol som pomoc s testovaním.

## Čo bude ďalej

Natrvalo som zatiaľ neprešiel, Detour ešte len skúšam. Ak chceš mať synchronizáciu pod kontrolou a neprekáža ti mladý projekt, vyskúšaj ho. Ak potrebuješ YubiKey bez ďalšieho nastavovania, Termius ho podporuje priamo.

ssh-touch-agent sa hodí, ak máš Mac, FIDO2 kľúč a appku, ktorá vie použiť ssh-agent. Ak používaš SSH iba v termináli, možno ti stačí `ssh` z Homebrew. Podrobnosti sú v README.

<a class="repo-card" href="https://github.com/jozefrebjak/ssh-touch-agent" target="_blank" rel="noopener">
  <span class="repo-card__mark" aria-hidden="true">
    <svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z"/></svg>
  </span>
  <span class="repo-card__body">
    <span class="repo-card__name">jozefrebjak/ssh-touch-agent</span>
    <p class="repo-card__desc">YubiKey a iné FIDO2 kľúče na SSH v appkách pre macOS, s výzvou na celú obrazovku, keď kľúč čaká na dotyk alebo PIN.</p>
    <span class="repo-card__meta">
      <span class="repo-card__tag">MIT</span>
      <span class="repo-card__tag">sh / JXA</span>
      <span class="repo-card__tag">macOS</span>
    </span>
  </span>
  <span class="repo-card__cta">Pozri na GitHube →</span>
</a>

---

Ak používaš YubiKey na SSH inak alebo máš s Detourom vlastnú skúsenosť, ozvi sa mi na [LinkedIn](https://www.linkedin.com/in/jozefrebjak/) alebo [GitHube](https://github.com/jozefrebjak).
