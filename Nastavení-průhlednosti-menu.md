EDIT: Nyní se dělá pomocí LayoutService. 
TODO: Upravit

Nastavení průhlednosti menu (např. na stránkách O nás a Tábor) se provádí pomocí service MenuService:

```typescript
import { MenuService } from "app/services/menu.service";

@Component({
  ...
})
export class MyExampleComponent implements OnInit, OnDestroy {
  
  constructor(private menuService:MenuService) {
  }

  ngOnInit() {
    this.menuService.transparent = true;
  }

  ngOnDestroy() {
    this.menuService.transparent = false;
  }

}