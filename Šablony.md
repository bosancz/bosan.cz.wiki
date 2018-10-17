Šablony jsou psané v HTML se [syntaktickými prvky frameworku Angular](https://angular.io/guide/template-syntax). Kromě standardních prvků lze použít další prvky specifické pro tento web:

**Odkazy:**
 - Odkaz pro sdílení na sociálních sítích
 - Odkaz do interní sekce

**Formát dat:**
 - Doplnění názvu a barvy oddílu
 - Zobrazení rozsahu dat

## Odkaz pro sdílení na sociálních sítích

Pro sdílení na sociálních sítích lze použít direktivu [ShareUrlDirective](https://github.com/bosancz/bosan.cz/blob/master/src/app/directives/share-url.directive.ts). Tuto direktivu připojíme k odkazu použitím parametru ```shareUrl```, viz příklady níže.

Po kliknutí na odkaz s direktivou bude nejdřív zjištěno, zda prohlížeč podporuje metodu [navigator.share](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/share). Pokud ano, bude url předána této metodě. Pokud ne, bude otevřen dialog s komponentou [SharingModalComponent](https://github.com/bosancz/bosan.cz/tree/master/src/app/components/sharing-modal).

```html
<!-- Jednoduché sdílení aktuální URL --->
<a shareUrl>Sdílet</a>

<!-- Jednoduché sdílení vybrané URL --->
<a shareUrl="http://example.com">Sdílet</a>

<!-- Ruční nastavení názvu a popisu pro navigator.share --->
<a shareUrl [shareData]="{title:'Název sdíleného',text:'Popis sdíleného'}">Sdílet</a>
```

## Odkaz do interní sekce

Použijeme direktivu [AdminLinkDirective](https://github.com/bosancz/bosan.cz/blob/master/src/app/directives/admin-link.directive.ts). Odkaz funguje jen při stisknutém tlačítku SHIFT a přihlášeném uživateli s odpovídajícím oprávněním.

```html
<a [adminLink]="'/interni/akce/' + event._id">{{event.name}}</a>
```
## Doplnění názvu a barvy oddílu

Pokud mám kód oddílu (např. ```member.group```), dostanu barvu a název jednodušše pomoci [GroupPipe](https://github.com/bosancz/bosan.cz/blob/master/src/app/pipes/group.pipe.ts):

```html
<span [style.background-color]="member.group | group:'color'">{{member.group | group:'name'}}</span>
```

## Zobrazení rozsahu dat
Je možno použít [DateRangePipe](https://github.com/bosancz/bosan.cz/blob/master/src/app/pipes/date-range.pipe.ts). 
 - Vstupním parametrem musí být pole dvou dat ve formátu přijatelném pro konstruktor objektu [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
 - Dalšími parametry jsou:
   1. Formát prvního data v případě odlišných let a formát druhého data (výchozí "d. M. y")
   2. Formát prvního data v případě odlišných měsíců (výchozí "d. M.")
   3. Formát prvního data v případě odlišných dnů (výchozí "d.")
   4. Oddělovač rozsahu dat (výchozí " ~ "), použije se, nejsou data stejná

```html
<!-- výchozí hodnoty -->
{{[event.dateFrom,event.dateTill] | dateRange}}

<!-- manuální specifikace formátu -->
{{[event.dateFrom,event.dateTill] | dateRange:"d. M. y":"d. M.":"d.":" - "}}
```