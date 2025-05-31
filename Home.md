### Running the code

To run the module using npm:

- `npm install`
  - `npm run build` or `npm run watch`

To run the module without npm/webpack:

- Open `module.json`
  - Modify `"esmodules": ["bundle/tactical-grid.js"],` to point to `"esmodules": ["tactical-grid.js"],`

## Adding module and game system support

TacticalGrid loads code related to 3rd party systems and modules dynamically.

To help maintain it please follow the structure outline in [Module support](#module-support) and [Game System support](#game-system-support)

### Module support

Create a new script file in `scripts/modules/` and add hook calls, wrappers and any other code within a function of this signature:

```js
export function register() {}
```

Call this function within `externalSupport.js` inside `registerModules` as so:

```js
if (game.modules.get('module-id')?.active) import('./modules/yourModuleScript.js').then((module) => module.register());
```

### Game System support

Create a new script file in `scripts/systems/`

```js
import { GenericSystem } from './generic.js';

export default class NewGameSystem extends GenericSystem {
  /** @override */
  static onInit() {
     super.onInit()
  }

  /** @override */
  static getTokenRange(token) {
    [5];
  }

  /** @override */
  static getItemRange(item, token) {
    return [5, 10, 60];
  }

  /** @override */
  static getItemFromMacro(macro, actor) {
    return null;
  }
}
```

Register this new system within `externalSupport.js` inside `registerGameSystem` as so:

```js
    case 'gameSystemId':
      gameSystem = (await import('./systems/yourSystemScript.js')).default;
      break;
```

- onInit
    - This function is called on game 'init'
    - This is where you'd register `renderActorSheetV2` and any other custom logic 