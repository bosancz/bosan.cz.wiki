Notifikace jsou řešeny pomocí service ToastService:

```typescript
import { ToastService } from "app/services/toast.service";

@Component({
  ...
})
export class MyExampleComponent {
  
  constructor(private toastService:ToastService) { }

  displayToast(){
    this.toastService.toast("My example message.");
  }

}