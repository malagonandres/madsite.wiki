# Angular material

`
ng add @angular/material
`

`
ng g m material
`

```
import { NgModule } from '@angular/core';

import { MatToolbarModule } from '@angular/material/toolbar';
import { MatButtonModule } from '@angular/material/button';

const materialModules = [MatToolbarModule, MatButtonModule];

@NgModule({
  declarations: [],
  imports: materialModules,
  exports: materialModules
})
export class MaterialModule {}
```

Import the MaterialModule in appModule