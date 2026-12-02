# Plano de Atualização: Laravel 8 → Laravel 13 + PHP 8.4 + Vue 3

**Data de criação:** 2025
**Escopo:** Backend (Laravel) + Frontend (Vue.js) — análise completa do código e da documentação
**Status:** Apenas planejamento, nenhuma alteração foi feita

---

## Visão Geral das Versões

| Componente | Atual | Alvo |
|---|---|---|
| PHP | 7.3 / 8.0 | 8.4.27 |
| Laravel | 8.x | 13.x |
| Vue.js | 2.6.12 | 3.x (última estável) |
| Vuex | 3.x | 4.x (compatível com Vue 3) |
| tymon/jwt-auth | 1.0.2 | 2.x (compatível com Laravel 10+) |
| beyondcode/laravel-websockets | 1.12 | Abandonado — substituir por Laravel Reverb |
| fruitcake/laravel-cors | 2.x | Remover — CORS é nativo no Laravel 11+ |
| fideloper/proxy | 4.x | Remover — TrustProxies é nativo |
| laravel/ui | 3.2.1 | 4.x |
| doctrine/dbal | 3.x | Remover — desnecessário no Laravel 10+ |
| pusher/pusher-php-server | ~3.0 | ^8.0 (compatível com Reverb) |
| Laravel Mix | 6.x | Substituir por Vite |
| Axios | 0.21 | 1.x |
| laravel-echo | 2.x | 2.x (manter, compatível com Reverb) |

---

## Parte 1: Backend (Laravel + PHP)

### 1.1 — Estrutura de Bootstrapping (BREAKING)

**Problema:** Laravel 11+ eliminou `app/Http/Kernel.php` e migrou para `bootstrap/app.php` como ponto central de configuração de middleware. O array `providers` em `config/app.php` também foi removido.

#### `app/Http/Kernel.php`

O arquivo inteiro deixou de existir. Todo o seu conteúdo precisa ser migrado para `bootstrap/app.php`.

- **Global middleware** (`$middleware`): migrar para `->withMiddleware()` no `bootstrap/app.php`
  - `\Fruitcake\Cors\HandleCors::class` → substituir pelo middleware CORS nativo (já incluído no Laravel)
  - `\App\Http\Middleware\TrustProxies::class` → continua existindo, mas o registro muda
  - Os demais (`PreventRequestsDuringMaintenance`, `ValidatePostSize`, `TrimStrings`, `ConvertEmptyStringsToNull`) continuam existindo, o registro muda

- **Middleware groups** (`$middlewareGroups`): os grupos `web` e `api` passam a ser configurados via `appendToGroup` / `prependToGroup` no `bootstrap/app.php`

- **Route middleware** (`$routeMiddleware`): passa a ser registrado via `alias()` dentro de `->withMiddleware()`. Os aliases `jwt.auth` e `admin` precisam ser registrados lá.

#### `config/app.php` — Providers

Laravel 11+ usa `bootstrap/providers.php`. O array `providers` em `config/app.php` foi removido.

**Providers que precisam ir para `bootstrap/providers.php`:**
```php
App\Providers\AppServiceProvider::class,
App\Providers\AuthServiceProvider::class,
App\Providers\BroadcastServiceProvider::class,
App\Providers\EventServiceProvider::class,
App\Providers\RouteServiceProvider::class,          // ver seção 1.2
Tymon\JWTAuth\Providers\LaravelServiceProvider::class,
// BeyondCode\LaravelWebSockets\WebSocketsServiceProvider → REMOVER (ver seção 1.5)
App\Providers\SystemSettingsServiceProvider::class,
```

---

### 1.2 — RouteServiceProvider (BREAKING)

**Problema:** No Laravel 11+, o `RouteServiceProvider` não é mais obrigatório. As rotas são carregadas automaticamente via convenção. O mecanismo de `$namespace` para controllers foi removido no Laravel 10+.

**O que precisa mudar:**

1. **Controller namespace** (`protected $namespace = 'App\\Http\\Controllers'`): este mecanismo não existe mais. Todas as rotas em `api.php` e `web.php` que usam string shorthand precisam ser convertidas para a sintaxe de array:
   ```php
   // Antes
   Route::post('/', 'UserController@store');

   // Depois
   use App\Http\Controllers\UserController;
   Route::post('/', [UserController::class, 'store']);
   ```
   **Arquivos afetados:** `routes/api.php` (~30 rotas) e `routes/web.php` (~15 rotas).

2. **Rate Limiting** (`configureRateLimiting()`): mover para `AppServiceProvider::boot()`. A lógica dos limiters `store-events` e `api` não muda, apenas o local de registro.

3. **`$this->routes(function(){...})`**: o carregamento de rotas é automático no Laravel 11+. O provider pode ser simplificado drasticamente ou removido.

---

### 1.3 — Remoção de Packages Obsoletos (BREAKING)

#### `fruitcake/laravel-cors`
Abandonado. O middleware `HandleCors` já está embutido no Laravel 11+.

- Remover `"fruitcake/laravel-cors": "^2.0"` do `composer.json`
- Remover `\Fruitcake\Cors\HandleCors::class` do middleware global no `bootstrap/app.php`
- O `config/cors.php` continua sendo usado — a configuração do arquivo permanece válida

#### `fideloper/proxy`
Substituído nativamente. A classe `app/Http/Middleware/TrustProxies.php` que estende `Fideloper\Proxy\Handle` precisa ser atualizada.

- Remover `"fideloper/proxy": "^4.4"` do `composer.json`
- Atualizar `app/Http/Middleware/TrustProxies.php` para herdar de `Illuminate\Http\Middleware\TrustProxies`

#### `doctrine/dbal`
No Laravel 10+, operações de `column change` (ex.: `$table->text()->change()`) não exigem mais `doctrine/dbal`. Laravel usa gramática nativa.

- Remover `"doctrine/dbal": "^3.3"` do `composer.json`
- O código de `EventController::updateColumn()` que chama `->change()` continua funcionando sem a dependência

---

### 1.4 — JWT Authentication (BREAKING)

**Problema:** `tymon/jwt-auth` v1.0.2 não é compatível com PHP 8.1+ nem com Laravel 10+. A v2.x suporta Laravel 10/11/12/13.

**O que precisa mudar:**

1. **`composer.json`**: alterar `"tymon/jwt-auth": "1.0.2"` para `"tymon/jwt-auth": "^2.0"`

2. **`app/Models/User.php`**: o contrato `JWTSubject` e os métodos `getJWTIdentifier()` e `getJWTCustomClaims()` continuam na v2 sem alteração.

3. **`config/jwt.php`**: republicar após atualização (`php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider" --force`) pois algumas chaves mudaram entre v1 e v2.

4. **Middleware `jwt.auth`**: a classe `Tymon\JWTAuth\Http\Middleware\Authenticate` continua na v2. O alias no `bootstrap/app.php` permanece igual.

5. **`routes/web.php`** — token check na raiz:
   ```php
   \Tymon\JWTAuth\Facades\JWTAuth::setToken($token)->check()
   ```
   Funciona na v2, mas verificar pois o tratamento de exceções pode ter mudado. O try/catch existente já protege.

---

### 1.5 — WebSockets: beyondcode → Laravel Reverb (BREAKING)

**Problema:** `beyondcode/laravel-websockets` v1.12 está abandonado e não suporta Laravel 10+. O substituto oficial é o **Laravel Reverb**, nativo do Laravel 11+.

**O que remover:**
- `"beyondcode/laravel-websockets": "1.12"` do `composer.json`
- `BeyondCode\LaravelWebSockets\WebSocketsServiceProvider::class` dos providers
- `config/websockets.php` inteiro
- O comando `php artisan websockets:serve` é substituído por `php artisan reverb:start`

**O que adicionar:**
- `laravel/reverb` via `composer require laravel/reverb`
- Executar `php artisan reverb:install` para gerar `config/reverb.php`

**O que alterar:**

1. **`config/broadcasting.php`**: Reverb é compatível com o protocolo Pusher. A configuração do driver muda:
   ```php
   'pusher' => [
       'driver' => 'pusher',
       'key'    => env('REVERB_APP_KEY'),
       'secret' => env('REVERB_APP_SECRET'),
       'app_id' => env('REVERB_APP_ID'),
       'options' => [
           'host'   => env('REVERB_HOST', '127.0.0.1'),
           'port'   => env('REVERB_PORT', 8080),
           'scheme' => env('REVERB_SCHEME', 'http'),
           'useTLS' => false,
       ],
   ],
   ```

2. **`.env`**: renomear variáveis de `PUSHER_*` para `REVERB_*`. A porta padrão passa de 6001 para 8080.

3. **`app/Providers/BroadcastServiceProvider.php`**: no Laravel 11+ o broadcasting é auto-configurado. O provider pode ser removido e substituído por configuração no `bootstrap/app.php` via `->withBroadcasting()`.

4. **`routes/channels.php`**: sem alteração — a lógica de autorização de canal continua igual.

5. **`app/Events/EventCreated.php`**: sem alteração — `ShouldBroadcastNow` e `PrivateChannel` continuam funcionando.

---

### 1.6 — Rota de Broadcasting Auth (BREAKING)

**Problema:** Existe registro duplo do endpoint de auth do broadcast — um em `api.php` e outro em `BroadcastServiceProvider.php`:

```php
// api.php
Broadcast::routes(['middleware' => ['jwt.auth']]);

// BroadcastServiceProvider.php
Broadcast::routes(['prefix' => 'api', 'middleware' => ['jwt.auth']]);
```

**O que fazer:**
- Remover `BroadcastServiceProvider.php` ou esvaziá-lo
- Configurar o auth do broadcast no `bootstrap/app.php`:
  ```php
  ->withBroadcasting(function () {
      Broadcast::routes(['middleware' => ['jwt.auth']]);
  })
  ```

---

### 1.7 — `AuthController` e `AuthServiceProvider` (BREAKING)

**`AuthServiceProvider`:** no Laravel 11, este provider foi simplificado. O método `$policies` e `Gate::define` ainda funcionam, mas o provider como arquivo separado pode ser mesclado ao `AppServiceProvider`.

**`AuthController`:** o uso de `auth('api')` para JWT continua funcional na v2 do tymon. Sem alteração estrutural necessária.

**`User` model:** o trait `HasFactory` e `Authenticatable` continuam funcionando no Laravel 13. Sem alteração necessária.

---

### 1.8 — Middleware `Authenticate.php` e `RedirectIfAuthenticated.php` (MINOR)

**Problema:** os dois arquivos usam a constante `RouteServiceProvider::HOME`. Se o `RouteServiceProvider` for removido, a constante deixa de existir.

**O que fazer:** substituir `RouteServiceProvider::HOME` pela string literal `'/home'` nesses dois arquivos.

---

### 1.9 — Migrations (MINOR)

As migrations mais antigas (2014_*) usam a sintaxe `class CreateUsersTable extends Migration` em vez de `return new class extends Migration`. No Laravel 11+ a sintaxe antiga ainda funciona — não é necessário converter, mas o padrão mudou.

**Pontos adicionais a verificar:**
- A tabela `password_resets` foi renomeada para `password_reset_tokens` no Laravel 10+. Se o sistema de reset nativo não for usado, a tabela pode ficar como está.
- A `create_failed_jobs_table` tem schema levemente diferente do padrão do Laravel 11 — sem impacto funcional.

---

### 1.10 — `SystemSettingsServiceProvider` (MINOR)

O provider chama `system_setting::all()` no `boot()` via `Cache::rememberForever()`. O try/catch atual com `catch (\Exception $e)` cobre falhas de conexão com banco, incluindo `QueryException` e `PDOException`. Sem alteração necessária, mas vale confirmar o comportamento após a migração.

---

### 1.11 — `EventServiceProvider` (MINOR)

No Laravel 11+, `EventServiceProvider` foi removido como arquivo separado. O provider atual apenas registra `Registered → SendEmailVerificationNotification` (default do Laravel, não utilizado aqui pois o app usa JWT).

**O que fazer:**
- Remover `app/Providers/EventServiceProvider.php`
- O listener de `Registered` pode ir para `AppServiceProvider::boot()` ou ser removido

---

### 1.12 — Rate Limiting: `optional()` (MINOR)

```php
// Atual
Limit::perMinute($limit)->by(optional($request->user())->id ?: $request->ip());

// Moderno (PHP 8+)
->by($request->user()?->id ?: $request->ip())
```

Não é breaking, mas deve ser atualizado ao mover para o novo local (`AppServiceProvider::boot()`).

---

### 1.13 — `TrustHosts` Middleware (MINOR)

O arquivo `app/Http/Middleware/TrustHosts.php` existe mas está comentado no Kernel. No `bootstrap/app.php` simplesmente não inclui.

---

### 1.14 — `VerifyCsrfToken` (ATENÇÃO)

No Laravel 11+, a exclusão de CSRF para rotas API é automática — rotas `api` não usam `VerifyCsrfToken`. Verificar se o arquivo tem `protected $except = ['api/*']` e, se sim, o arquivo pode ser removido.

---

### 1.15 — `laravel/ui` (ATENÇÃO)

A versão atual `3.2.1` não é compatível com Laravel 13. Atualizar para `^4.0`. O helper `Auth::routes()` em `web.php` continua funcionando após a atualização do package.

---

### 1.16 — `pusher/pusher-php-server` (MINOR)

Versão atual `~3.0` é incompatível com Reverb. Atualizar para `^8.0` no `composer.json`.

---

## Parte 2: Itens Adicionais Identificados no Código

### 2.1 — `HomeController.php`

Existe no código mas não está descrito na documentação. Retorna a view `home`. As alterações de rota (string shorthand → array syntax) se aplicam à rota `/home` que aponta para ele.

### 2.2 — `AnalysysController.php`

Existe no código sem rotas registradas. Sem alteração necessária — apenas manter o padrão de namespace ao criar rotas futuramente.

### 2.3 — `ProfileController.php`

Tem CRUD completo registrado em `api.php` mas não está documentado. Herda `BaseController` normalmente — sem problemas.

### 2.4 — `Llm` model não estende `BaseModel`

`app/Models/llm.php` estende `Model` diretamente em vez de `BaseModel`. Não é breaking, mas quebra o padrão do projeto.

### 2.5 — `Route::view('/dashboards', 'dashboards')` em `web.php`

`Route::view()` continua funcionando no Laravel 13 sem alteração.

### 2.6 — `setToken()->check()` em `web.php`

```php
\Tymon\JWTAuth\Facades\JWTAuth::setToken($token)->check()
```
Funciona na v2 do tymon. O try/catch existente protege contra tokens inválidos.

### 2.7 — `Auth::routes()` em `web.php`

Gerado pelo `laravel/ui`. Continua funcionando após atualização para v4.

---

## Parte 3: Frontend — Análise Completa (Vue 2 → Vue 3)

---

### 3.1 — Versões e Packages (BREAKING)

**Versões alvo:**
- Vue: `^3.x` (última estável)
- Vuex: `^4.x` (compatível com Vue 3, mantém a mesma API)
- `vue-loader`: `^17.x`
- `vue-template-compiler`: **remover** — não existe no Vue 3
- `laravel-mix`: **remover** — substituído por Vite
- `axios`: `^1.x`
- `laravel-echo`: `^2.x` (manter — compatível com Reverb)
- `pusher-js`: `^8.x` (manter)
- `popper.js`: **remover** — Bootstrap 5 inclui Popper embutido

**Adicionar:**
- `mitt`: biblioteca leve para EventBus (substitui `new Vue()`)
- `vite`: `^6.x`
- `@vitejs/plugin-vue`: `^5.x`
- `laravel-vite-plugin`: `^1.x`

**`package.json` — mudanças no `scripts`:**
- Antes (Mix): `"dev": "npm run development"`, `"development": "mix"`
- Depois (Vite): `"dev": "vite"`, `"build": "vite build"`

---

### 3.2 — Build: Laravel Mix → Vite (BREAKING)

**O que remover:**
- `webpack.mix.js`
- `laravel-mix` do `devDependencies`
- `resolve-url-loader`, `sass-loader` v11 (Vite processa Sass nativamente)

**O que criar — `vite.config.js`:**
```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [
        laravel({ input: ['resources/sass/app.scss', 'resources/js/app.js'], refresh: true }),
        vue(),
    ],
});
```

**O que alterar em `resources/views/layouts/app.blade.php`:**
Substituir as duas linhas com `asset()` pela diretiva Vite:
```blade
@vite(['resources/sass/app.scss', 'resources/js/app.js'])
```

**Variáveis de ambiente — prefixo muda:**
- `MIX_PUSHER_APP_KEY` → `VITE_REVERB_APP_KEY`
- `MIX_PUSHER_APP_CLUSTER` → `VITE_REVERB_APP_CLUSTER`
- `MIX_PUSHER_PORT` → `VITE_REVERB_PORT`
- Acesso no código: `process.env.MIX_*` → `import.meta.env.VITE_*`

---

### 3.3 — `app.js` — Ponto de entrada (BREAKING)

O arquivo inteiro usa a API Vue 2. Precisa ser reescrito.

**1. `window.Vue = require('vue').default`**
Substituir por `import { createApp } from 'vue'`.

**2. Vuex 3 → Vuex 4**

```js
// Antes
import Vuex from 'Vuex';
Vue.use(Vuex);
const store = new Vuex.Store({ state: { item: {...} } });

// Depois
import { createStore } from 'vuex';
const store = createStore({
    state() { return { item: {...} } },
    mutations: {
        setItem(state, item) { state.item = item; }
    }
});
```

A mutation `setItem` precisa ser criada agora porque `Table.vue` faz mutação direta de state (ver seção 3.7).

**3. `Vue.component()` — 35 registros globais**
Converter todos para `app.component()` após `createApp()`. Converter todos os `require()` para `import` estático.

**4. `Vue.filter()` — 7 filtros globais (BREAKING)**
Filtros globais foram **removidos** do Vue 3. Estratégia:
- Criar `resources/js/utils/filters.js` com as 7 funções exportadas
- Registrar via `app.config.globalProperties.$filters = { ...filters }`
- Substituir `{{ value | filterName }}` por `{{ $filters.filterName(value) }}` em todos os templates

| Filtro | Componentes que usam |
|---|---|
| `formatDateTime` | `Account.vue`, `Table.vue`, `EventDetailed.vue`, `Users.vue` |
| `formatDateTimeStamp` | `Classification.vue`, `EventAttributes.vue`, `Ids.vue`, `Llm.vue`, `Type.vue`, `Users.vue`, `EventDetailed.vue` |
| `formatNextPrevButton` | `Paginate.vue` |
| `formatYesNo` | `Table.vue` |
| `formatTypeField` | `Table.vue` |
| `formatIntrusionNormalField` | `Table.vue`, `EventDetailed.vue` |

**5. `new Vue({el: '#app', store})`**
Substituir por:
```js
const app = createApp({});
app.use(store);
app.config.globalProperties.$filters = filters;
app.mount('#app');
```

---

### 3.4 — `eventBus.js` — EventBus via `new Vue()` (BREAKING)

```js
// Atual — INVÁLIDO no Vue 3
import Vue from 'vue';
export const EventBus = new Vue();
```

Substituir por:
```js
import mitt from 'mitt';
export const EventBus = mitt();
```

**Diferença de API:**

| Vue 2 | mitt (Vue 3) |
|---|---|
| `EventBus.$emit('evento', payload)` | `EventBus.emit('evento', payload)` |
| `EventBus.$on('evento', handler)` | `EventBus.on('evento', handler)` |
| `EventBus.$off('evento', handler)` | `EventBus.off('evento', handler)` |

**12 componentes afetados:**

| Componente | Emite | Escuta |
|---|---|---|
| `AddCancelButtons.vue` | `save` | — |
| `UpdatesButton.vue` | `update` | — |
| `ModalDelete.vue` | `deleteRecord` | — |
| `Search.vue` | `setUrlFilter`, `loadList` | — |
| `Paginate.vue` | `paginate` | — |
| `Classification.vue` | — | `loadList`, `setUrlFilter`, `paginate`, `deleteRecord`, `update`, `save` |
| `EventAttributes.vue` | — | `loadList`, `setUrlFilter`, `paginate`, `deleteRecord`, `update`, `save` |
| `Events.vue` | — | `loadList`, `setUrlFilter`, `paginate` |
| `Ids.vue` | — | `loadList`, `setUrlFilter`, `paginate`, `deleteRecord`, `update`, `save` |
| `Llm.vue` | — | `loadList`, `setUrlFilter`, `paginate`, `deleteRecord`, `update`, `save` |
| `Type.vue` | — | `loadList`, `setUrlFilter`, `paginate`, `deleteRecord`, `update`, `save` |
| `Users.vue` | — | `loadList`, `setUrlFilter`, `paginate`, `deleteRecord`, `update`, `save` |

Nos 7 componentes consumidores (Classification, EventAttributes, Events, Ids, Llm, Type, Users), adicionar `beforeUnmount()` chamando `EventBus.off()` para cada listener registrado em `mounted()`. Sem isso os listeners se acumulam a cada remontagem do componente.

---

### 3.5 — `bootstrap.js` (BREAKING)

**1. Todos os `require()` → `import` ESM**
Vite não suporta CommonJS por padrão. Cada `require()` precisa virar `import`.

**2. `window.Popper = require('popper.js').default`**
Remover inteiramente. Bootstrap 5 já inclui Popper 2 embutido. Remover `popper.js` do `package.json`.

**3. `process.env.MIX_PUSHER_*` → `import.meta.env.VITE_REVERB_*`**

```js
// Antes
key: process.env.MIX_PUSHER_APP_KEY,
wsPort: process.env.MIX_PUSHER_PORT || 6001,

// Depois
key: import.meta.env.VITE_REVERB_APP_KEY,
wsPort: import.meta.env.VITE_REVERB_PORT ?? 8080,
```

**4. Configuração do Echo para Reverb**
O broadcaster muda de `'pusher'` para `'reverb'` e a porta padrão passa para 8080:

```js
window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env.VITE_REVERB_APP_KEY,
    wsHost: import.meta.env.VITE_REVERB_HOST ?? window.location.hostname,
    wsPort: import.meta.env.VITE_REVERB_PORT ?? 8080,
    wssPort: import.meta.env.VITE_REVERB_PORT ?? 8080,
    forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'http') === 'https',
    enabledTransports: ['ws', 'wss'],
    authEndpoint: '/api/broadcasting/auth',
    auth: { headers: { Authorization: currentToken, Accept: 'application/json' } },
});
```

**5. Axios interceptor — adicionar optional chaining:**

```js
// Antes — trava se error.response for undefined (erros de rede)
if (error.response.status == 401 && error.response.data.message == 'Token has expired')

// Depois
if (error.response?.status == 401 && error.response?.data?.message == 'Token has expired')
```

---

### 3.6 — `utils/functions.js` — `API_URL` hardcoded (MÉDIO)

```js
// Antes
export const API_URL = 'http://localhost:8000';

// Depois
export const API_URL = import.meta.env.VITE_API_URL ?? 'http://localhost:8000';
```

Adicionar `VITE_API_URL=http://localhost:8000` no `.env`.

Também adicionar optional chaining em `axiosPost` e `axiosPatch` onde acessam `errors.response.data.message` e `errors.response.data.errors` sem proteção.

---

### 3.7 — `Table.vue` — Problemas específicos Vue 3 (BREAKING)

Este é o componente mais crítico — usado por todos os módulos CRUD.

**Problema 1: `v-if` + `v-for` no mesmo elemento**

No Vue 3, `v-if` tem **maior prioridade** que `v-for` (invertido do Vue 2). O `<th>` no `<thead>` e o `<td>` no `<tbody>` combinam os dois — no Vue 3, a variável do loop não existe quando `v-if` tenta avaliá-la.

```html
<!-- Problemático no Vue 3 -->
<th v-for="t, key in title" :key="key" v-if="t.type != 'buttonModal' && t.hidden == 'false'">

<!-- Correto -->
<template v-for="t, key in title" :key="key">
    <th v-if="t.type != 'buttonModal' && t.hidden == 'false'">...</th>
</template>
```

Mapear e corrigir todas as ocorrências no arquivo (há pelo menos 4).

**Problema 2: 5 filtros no template**
Converter todos `{{ value | filterName }}` para `{{ $filters.filterName(value) }}`.

**Problema 3: Mutação direta de state Vuex**
```js
// Problemático
this.$store.state.item = obj;

// Correto — usar a mutation criada no store
this.$store.commit('setItem', obj);
```

**Problema 4: `v-else if` → `v-else-if`**
```html
<!-- Sintaxe errada mesmo no Vue 2 -->
<div v-else if="classList == 'event'">

<!-- Correto -->
<div v-else-if="classList == 'event'">
```

---

### 3.8 — `Dashboards.vue` — `this.$set()` removido (BREAKING)

```js
// Inválido no Vue 3
this.$set(this.customFilterValues, f.field_name, '');

// Vue 3 — reatividade via Proxy, atribuição direta funciona
this.customFilterValues[f.field_name] = '';
```

Ocorre em dois métodos: `loadDashboardFilters()` e `resetValues()`.

---

### 3.9 — `SystemSettings.vue` — `v-if` + `v-for` no mesmo elemento (BREAKING)

**Ocorrência 1 — loop principal:**
```html
<!-- Problemático -->
<div v-for="(setting, index) in settings" :key="index" v-if="setting.active == 1">

<!-- Correto -->
<template v-for="(setting, index) in settings" :key="index">
    <div v-if="setting.active == 1" ...>
    </div>
</template>
```

**Ocorrências 2 e 3 — dentro do `<select>` para timezones e LLMs:**
```html
<!-- Problemático -->
<optgroup v-if="setting.attribute === 'timezone_selected'" v-for="(zones, region) in timezones">
<option v-if="setting.attribute === 'llm_standard'" v-for="llm in llms">
```
Ambos precisam ser separados com `<template v-for>`.

---

### 3.10 — `EventDetailed.vue` — Filtros inline (BREAKING)

```html
{{ ($store.state.item.intrusion_normal || event.intrusion_normal) | formatIntrusionNormalField }}
{{ $store.state.item.event_date_time || event.event_date_time | formatDateTime }}
```

A segunda expressão tem um bug de precedência preexistente no Vue 2: o `|` aplica somente sobre `event.event_date_time`, não sobre toda a expressão OR. No Vue 3 filtros não existem — a expressão precisa ser reescrita como método explícito, o que corrige o bug como efeito colateral.

---

### 3.11 — `Toast.vue` — `this.` em template (MENOR)

```html
<!-- Vue 3 não aceita this. em templates -->
<div :class="styleBody" v-if="this.type == 'danger' && ...">

<!-- Correto -->
<div :class="styleBody" v-if="type == 'danger' && ...">
```

---

### 3.12 — `SeverityDashboard.vue` e `CategoriesDashboard.vue` (SEM BREAKING CHANGE)

Ambos já usam `beforeUnmount()` em vez de `beforeDestroy()` — prontos para Vue 3 nesse aspecto. Sem breaking changes além da conversão de `require` para `import` pelo Vite.

---

### 3.13 — Axios 1.x — Breaking changes relevantes

Axios 1.x é mais estrito com erros de rede: se uma requisição falha sem resposta HTTP (timeout, sem conexão), `error.response` é `undefined`.

**Em `bootstrap.js`:** `error.response.status` sem guard trava. Proteger com `error.response?.status`.

**Em `functions.js`:** `axiosPost` e `axiosPatch` acessam `errors.response.data.message` e `errors.response.data.errors` sem `?.`. Adicionar optional chaining nos dois helpers.

---

## Parte 4: Ordem de Execução Completa

```
FASE 0 — TESTES DO ESTADO ATUAL (antes de qualquer mudança)

  OBJETIVO: capturar o comportamento atual do sistema em testes automatizados.
  Esses testes passam no Laravel 8 e servem como rede de segurança durante toda
  a migração. Cada fase posterior termina com ./vendor/bin/phpunit verde.

  --- Setup do ambiente de testes ---

  Passo 0.1. Habilitar SQLite in-memory no phpunit.xml:
               Descomentar as duas linhas:
                 <server name="DB_CONNECTION" value="sqlite"/>
                 <server name="DB_DATABASE" value=":memory:"/>
               Isso isola completamente os testes do banco de desenvolvimento.

  Passo 0.2. Criar tests/TestCase.php base com trait RefreshDatabase e seed
             seletivo. O RefreshDatabase recria o schema em cada teste; o seed
             popula apenas o mínimo necessário para cada suite.
             O seed mínimo reutilizável precisa de:
               - 2 profiles (Administrador, Usuário) — obrigatório para auth
               - 1 user admin com updated_pass=1 — para testes de JWT
               - system_settings com block_user=Yes, pass_complexity=Yes,
                 all_events=No, request_per_minute=1000
               - 3 classifications (Baixo, Médio, Alto)
               - 1 ids_agent para os testes de ingest

  Passo 0.3. Criar factories para os models que não as têm:
               - ProfileFactory
               - ClassificationFactory
               - TypeFactory
               - IdsAgentFactory (model ids_agent)
               - AnalysysFactory
               - EventFactory
               - SystemSettingFactory
               - LoginErrorFactory
             A UserFactory já existe mas está desatualizada (falta profiles_id,
             updated_pass). Atualizar para incluir esses campos.

  Passo 0.4. Verificar que ./vendor/bin/phpunit roda sem erros no estado atual
             antes de escrever qualquer teste novo.

  --- Suite 1: AuthController ---
  Arquivo: tests/Feature/AuthControllerTest.php

  Casos de teste:

  test_login_com_credenciais_validas_retorna_token
    - Cria user com updated_pass=1
    - POST /api/login com email e senha corretos
    - Assertiva: status 201, response tem chave 'token'

  test_login_com_senha_errada_retorna_401
    - POST /api/login com senha incorreta
    - Assertiva: status 401, response tem chave 'error'

  test_login_com_usuario_inexistente_retorna_401
    - POST /api/login com email que não existe
    - Assertiva: status 401

  test_login_com_updated_pass_zero_retorna_428
    - Cria user com updated_pass=0
    - POST /api/login
    - Assertiva: status 428, response tem chave 'status' igual a 428

  test_login_bloqueia_apos_cinco_tentativas_erradas
    - block_user=Yes no config
    - POST /api/login 5x com senha errada
    - Sexta tentativa: assertiva status 403

  test_login_nao_bloqueia_quando_block_user_desativado
    - Forçar config block_user=No (ou criar system_setting com esse valor)
    - POST /api/login 6x com senha errada
    - Assertiva: nunca retorna 403, sempre retorna 401

  test_login_desbloqueado_apos_10_minutos
    - Cria LoginError com blocked=true e blocked_at 11 minutos atrás
    - POST /api/login com credenciais corretas
    - Assertiva: status 201 (não está mais bloqueado)

  test_login_ainda_bloqueado_antes_de_10_minutos
    - Cria LoginError com blocked=true e blocked_at 5 minutos atrás
    - POST /api/login com credenciais corretas
    - Assertiva: status 403

  test_logout_invalida_token
    - Faz login, pega token
    - POST /api/v1/logout com Authorization: Bearer {token}
    - Assertiva: status 201

  test_me_retorna_usuario_autenticado
    - Autentica via JWT
    - GET /api/v1/me
    - Assertiva: status 200, response contém email do user

  --- Suite 2: EventController — ingest (store) ---
  Arquivo: tests/Feature/EventIngestTest.php

  Este é o teste mais importante. Cada caso cobre um ramo do pipeline de ingest.

  test_ingest_basico_all_events_no
    - all_events=No, envia evento com classification=Alto, type=DDoS,
      analysys=texto, event_date_time, ids_id válido
    - Assertiva: status 201, evento criado no banco com
      intrusion_normal=Intrusion e classifications_id correto

  test_ingest_forca_intrusion_quando_all_events_no
    - all_events=No, envia sem campo intrusion_normal
    - Assertiva: evento salvo com intrusion_normal=Intrusion

  test_ingest_rejeita_normal_quando_all_events_no
    - all_events=No, envia intrusion_normal=Normal
    - Assertiva: status 401

  test_ingest_aceita_normal_quando_all_events_yes
    - all_events=Yes, envia intrusion_normal=Normal sem classification
    - Assertiva: status 201, evento salvo com intrusion_normal=Normal
      e classifications_id nulo

  test_ingest_aceita_intrusion_quando_all_events_yes
    - all_events=Yes, envia intrusion_normal=Intrusion com classification=Alto
    - Assertiva: status 201, classifications_id preenchido corretamente

  test_ingest_rejeita_intrusion_normal_invalido_quando_all_events_yes
    - all_events=Yes, envia intrusion_normal=INVALIDO
    - Assertiva: status 401

  test_ingest_rejeita_classification_inexistente
    - Envia classification=ClassificacaoQueNaoExiste
    - Assertiva: status 401

  test_ingest_cria_type_automaticamente_se_nao_existir
    - Envia type=NovoTipoInexistente
    - Assertiva: status 201, registro criado na tabela types

  test_ingest_reutiliza_type_existente
    - Envia type=DDoS (já existe no seed)
    - Assertiva: status 201, nenhum registro novo criado em types

  test_ingest_cria_analysys_para_cada_evento
    - Envia dois eventos com o mesmo texto de analysys
    - Assertiva: dois registros distintos criados na tabela analysys

  test_ingest_remove_campos_de_atributos_desabilitados
    - Cria event_attribute com enabled=0 e field_name=campo_secreto
    - Envia evento com campo_secreto=valor
    - Assertiva: status 201, evento salvo, campo não está no registro
      (não causa erro de coluna desconhecida)

  test_ingest_retorna_500_para_coluna_desconhecida
    - Envia evento com campo_inexistente=valor (sem event_attribute
      correspondente)
    - Assertiva: status 500

  test_ingest_dispara_evento_de_broadcast
    - Mock ou fake do evento EventCreated com Event::fake()
    - Envia evento válido
    - Assertiva: Event::assertDispatched(EventCreated::class)

  --- Suite 3: EventController — queries ---
  Arquivo: tests/Feature/EventQueryTest.php

  test_index_retorna_apenas_eventos_de_hoje
    - Cria 2 eventos de hoje e 1 de ontem
    - GET /api/v1/event (autenticado)
    - Assertiva: retorna 2 registros, não inclui o de ontem

  test_index_retorna_no_maximo_100_eventos
    - Cria 110 eventos de hoje
    - GET /api/v1/event
    - Assertiva: count do response é 100

  test_get_all_retorna_paginado
    - Cria 25 eventos
    - GET /api/v1/event/get/all
    - Assertiva: response tem estrutura de paginação Laravel (data, total,
      per_page, current_page)

  test_get_all_filtra_por_descricao
    - Cria eventos com descriptions distintas
    - GET /api/v1/event/get/all?filter=description:like:%alvo%
    - Assertiva: retorna só os que contêm 'alvo' na description

  test_get_all_filtra_por_data
    - Cria eventos em datas diferentes
    - GET com filterDate
    - Assertiva: retorna só os do intervalo

  test_get_single_retorna_evento_com_relacionamentos
    - Cria evento com classification, type, analysys, idsAgent
    - GET /api/v1/event/{id}
    - Assertiva: response contém objetos aninhados classification, type,
      analysys, ids_agent

  test_get_dashboards_retorna_estrutura_esperada
    - Cria alguns eventos
    - GET /api/v1/event/get/dashboards
    - Assertiva: response tem chaves totalEvents, totalIntrusions, totalNormal,
      totalsByDay, classifications, types

  test_get_dashboards_filtra_por_ids_agent
    - Cria 3 eventos de ids_agent A e 2 de ids_agent B
    - GET /api/v1/event/get/dashboards?ids={id_do_A}
    - Assertiva: totalEvents = 3

  --- Suite 4: EventController — schema dinâmico ---
  Arquivo: tests/Feature/EventSchemaTest.php

  test_adicionar_coluna_text_na_tabela_events
    - POST /api/v1/event-attribute com type_field=text
    - Assertiva: Schema::hasColumn('events', field_name) é true

  test_adicionar_coluna_textarea_na_tabela_events
    - POST /api/v1/event-attribute com type_field=textarea
    - Assertiva: coluna existe e é do tipo TEXT

  test_remover_coluna_ao_deletar_atributo
    - Cria atributo (adiciona coluna), depois DELETE /api/v1/event-attribute/{id}
    - Assertiva: Schema::hasColumn('events', field_name) é false

  test_atualizar_tipo_de_coluna
    - Cria atributo text, depois PATCH com type_field=textarea
    - Assertiva: coluna existe (não valida tipo no nível de teste, apenas
      que não lançou exceção e retornou 201)

  test_rejeita_field_name_invalido
    - POST com field_name='123campo' (começa com número)
    - Assertiva: status de erro (422 ou 500)

  test_ingest_com_campo_customizado_habilitado
    - Cria atributo com field_name=severidade, enabled=1
    - Envia evento com severidade=critico
    - Assertiva: evento salvo com severidade=critico

  --- Suite 5: UserController ---
  Arquivo: tests/Feature/UserControllerTest.php

  test_criar_usuario_como_admin
    - Autenticado como admin
    - POST /api/v1/user com dados válidos
    - Assertiva: status 201, registro no banco

  test_criar_usuario_sem_autenticacao_retorna_401
    - POST /api/v1/user sem token
    - Assertiva: status 401

  test_criar_usuario_sem_perfil_de_admin_retorna_403
    - Autenticado como usuário comum (profile Usuário)
    - POST /api/v1/user
    - Assertiva: status 403

  test_update_password_com_complexidade_ativada
    - pass_complexity=Yes
    - POST /api/user/update-password com senha fraca
    - Assertiva: status 400 ou equivalente de erro

  test_update_password_com_senha_forte
    - pass_complexity=Yes
    - POST /api/user/update-password com senha que atende todos os critérios
    - Assertiva: status 201, updated_pass=1 no banco

  test_update_password_sem_complexidade
    - pass_complexity=No
    - POST /api/user/update-password com senha simples (ex: '123')
    - Assertiva: status 201

  test_admin_resetar_senha_de_outro_usuario_seta_updated_pass_zero
    - Admin faz PATCH /api/v1/user/{id} passando nova senha para outro user
    - Assertiva: updated_pass=0 no banco para o user alvo

  test_usuario_atualizar_propria_senha_mantem_updated_pass_um
    - User faz PATCH /api/v1/user/{proprio_id} com nova senha
    - Assertiva: updated_pass=1

  --- Suite 6: SystemSettingController ---
  Arquivo: tests/Feature/SystemSettingTest.php

  test_index_retorna_apenas_settings_ativas
    - system_settings tem active=1 e active=0
    - GET /api/v1/system-settings (admin)
    - Assertiva: response não contém settings com active=0

  test_update_setting_valido
    - PATCH /api/v1/system-settings com {block_user: 'No'}
    - Assertiva: status 201, valor atualizado no banco

  test_update_request_per_minute_acima_de_5000_retorna_422
    - PATCH /api/v1/system-settings com {request_per_minute: 9999}
    - Assertiva: status 422

  test_update_request_per_minute_no_limite_aceita
    - PATCH /api/v1/system-settings com {request_per_minute: 5000}
    - Assertiva: status 201

  test_update_invalida_cache_de_system_settings
    - Coloca algo no cache 'system_settings'
    - Faz PATCH numa setting
    - Assertiva: Cache::has('system_settings') é false após o update

  --- Suite 7: Traits (Unit tests) ---
  Arquivo: tests/Unit/PasswordValidationTraitTest.php

  Estes são testes unitários puros — sem banco, sem HTTP.

  test_senha_valida_retorna_true
    - PasswordValidationTrait::passwordValidate('Abc@1234')
    - Assertiva: true

  test_senha_curta_retorna_false
    - passwordValidate('Ab@1') → false

  test_senha_sem_maiuscula_retorna_false
    - passwordValidate('abc@1234') → false

  test_senha_sem_minuscula_retorna_false
    - passwordValidate('ABC@1234') → false

  test_senha_sem_numero_retorna_false
    - passwordValidate('Abc@abcd') → false

  test_senha_sem_especial_retorna_false
    - passwordValidate('Abcd1234') → false

  Arquivo: tests/Unit/FieldNameValidatorTest.php

  test_field_name_valido_nao_lanca_excecao
    - validateFieldName('campo_valido') → sem exceção

  test_field_name_comecando_com_numero_lanca_excecao
    - validateFieldName('1campo') → Exception

  test_field_name_com_espaco_lanca_excecao
    - validateFieldName('campo invalido') → Exception

  test_field_name_com_hifen_lanca_excecao
    - validateFieldName('campo-invalido') → Exception

  Arquivo: tests/Unit/BaseControllerFilterTest.php

  test_filter_string_simples_monta_query_correta
    - Instancia o BaseController com model mock ou modelo real via RefreshDatabase
    - Passa filter='description:like:%teste%'
    - Assertiva: query gerada contém a cláusula WHERE correta

  test_filter_com_filterDate_from_e_to
    - filter='description:like:%x%&filterDate=field:event_date_time;from:2025-01-01T00:00;to:2025-12-31T23:59'
    - Assertiva: query tem cláusula whereBetween

  --- Resumo de arquivos e factories a criar ---

  Factories novas (além de atualizar UserFactory):
    - database/factories/ProfileFactory.php
    - database/factories/ClassificationFactory.php
    - database/factories/TypeFactory.php
    - database/factories/IdsAgentFactory.php
    - database/factories/AnalysysFactory.php
    - database/factories/EventFactory.php
    - database/factories/SystemSettingFactory.php
    - database/factories/LoginErrorFactory.php

  Arquivos de teste a criar:
    - tests/Feature/AuthControllerTest.php          (10 casos)
    - tests/Feature/EventIngestTest.php             (12 casos)
    - tests/Feature/EventQueryTest.php              (8 casos)
    - tests/Feature/EventSchemaTest.php             (6 casos)
    - tests/Feature/UserControllerTest.php          (8 casos)
    - tests/Feature/SystemSettingTest.php           (5 casos)
    - tests/Unit/PasswordValidationTraitTest.php    (6 casos)
    - tests/Unit/FieldNameValidatorTest.php         (4 casos)
    - tests/Unit/BaseControllerFilterTest.php       (2 casos)

  Total: ~61 casos de teste

  Passo 0.5. Escrever e validar todos os testes acima com ./vendor/bin/phpunit.
             Todos devem passar ANTES de qualquer mudança de versão.
             Se algum falhar, corrigir o teste (não o código de produção) —
             a menos que revele um bug genuíno já existente.

FASE 1 — PREPARAÇÃO
  Passo 1.  Criar branch de atualização no git
  Passo 2.  Fazer backup do banco de dados
  Passo 3.  Instalar PHP 8.4.27 no ambiente

FASE 2 — ATUALIZAÇÃO DO COMPOSER (Backend)
  Passo 4.  Atualizar composer.json:
              Versões a atualizar:
                laravel/framework: "^13.0"
                laravel/ui: "^4.0"
                tymon/jwt-auth: "^2.0"
                pusher/pusher-php-server: "^8.0"
                nunomaduro/collision: "^8.0"
                phpunit/phpunit: "^11.0"
                laravel/sail: "^1.26"
                fakerphp/faker: "^1.23"
                mockery/mockery: "^1.6"
                php: "^8.4"
              Substituir:
                facade/ignition → "spatie/laravel-ignition": "^2.0"
              Remover:
                fruitcake/laravel-cors
                fideloper/proxy
                doctrine/dbal
                beyondcode/laravel-websockets
              Adicionar após outras atualizações:
                laravel/reverb
  Passo 5.  Executar composer update
  Passo 6.  Resolver conflitos de dependências

FASE 3 — NOVA ESTRUTURA DO BOOTSTRAP (Backend)
  Passo 7.  Criar/atualizar bootstrap/app.php com nova API do Laravel 13
  Passo 8.  Criar bootstrap/providers.php com os providers da aplicação
  Passo 9.  Remover app/Http/Kernel.php
  Passo 10. Registrar middleware aliases no bootstrap/app.php (jwt.auth, admin, SetLocaleFromCookie)
  Passo 11. Registrar middleware groups no bootstrap/app.php (web + api)
  Passo 12. Mover configureRateLimiting() para AppServiceProvider::boot()

FASE 4 — ROTAS (Backend)
  Passo 13. Converter todas as rotas em routes/api.php de string shorthand para array syntax:
              'UserController@store' vira [UserController::class, 'store']
              Adicionar imports use no topo do arquivo para cada controller
  Passo 14. Converter todas as rotas em routes/web.php da mesma forma
  Passo 15. Remover protected $namespace do RouteServiceProvider ou remover o provider inteiro

FASE 5 — PROVIDERS (Backend)
  Passo 16. Mesclar EventServiceProvider ao AppServiceProvider ou remover
  Passo 17. Atualizar AuthServiceProvider (simplificar ou mesclar ao AppServiceProvider)
  Passo 18. Atualizar BroadcastServiceProvider para nova configuração de auth do broadcast
  Passo 19. Verificar que SystemSettingsServiceProvider funciona com novo bootstrap

FASE 6 — MIDDLEWARE (Backend)
  Passo 20. Atualizar TrustProxies.php para herdar de Illuminate\Http\Middleware\TrustProxies
  Passo 21. Corrigir Authenticate.php e RedirectIfAuthenticated.php:
              substituir RouteServiceProvider::HOME por '/home'
  Passo 22. Verificar VerifyCsrfToken.php e remover se a exclusão api/* for redundante

FASE 7 — JWT (Backend)
  Passo 23. Publicar config do jwt-auth v2:
              php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider" --force
  Passo 24. Revisar config/jwt.php para novas/removidas configurações
  Passo 25. Testar login, logout e endpoint /me

FASE 8 — WEBSOCKETS / REVERB (Backend)
  Passo 26. Instalar Laravel Reverb: composer require laravel/reverb
  Passo 27. Executar: php artisan reverb:install
  Passo 28. Atualizar config/broadcasting.php para usar variáveis REVERB_*
  Passo 29. Atualizar .env:
              REVERB_APP_ID, REVERB_APP_KEY, REVERB_APP_SECRET
              REVERB_HOST=localhost, REVERB_PORT=8080, REVERB_SCHEME=http
  Passo 30. Remover config/websockets.php

FASE 9 — TESTES BACKEND
  Passo 31. php artisan optimize:clear
  Passo 32. php artisan migrate (verificar todas as migrations)
  Passo 33. php artisan db:seed (verificar seeders)
  Passo 34. php artisan serve e testar:
              POST /api/login
              GET /api/v1/event
              POST /api/v1/event (ingest)
  Passo 35. php artisan reverb:start e testar conexão WebSocket

FASE 10 — PACKAGES FRONTEND
  Passo 36. Atualizar package.json:
              Remover: laravel-mix, vue-template-compiler, popper.js, resolve-url-loader, sass-loader v11
              Atualizar: vue para ^3.x, vuex para ^4.x, axios para ^1.x
              Adicionar: vite, @vitejs/plugin-vue, laravel-vite-plugin, mitt
  Passo 37. Remover webpack.mix.js
  Passo 38. Criar vite.config.js
  Passo 39. npm install

FASE 11 — BLADE
  Passo 40. Atualizar resources/views/layouts/app.blade.php:
              Substituir as duas linhas com asset() por @vite() directive

FASE 12 — bootstrap.js
  Passo 41. Converter todos os require() para import ESM
  Passo 42. Remover window.Popper = require('popper.js')
  Passo 43. Atualizar configuração do Echo:
              broadcaster: 'reverb'
              Substituir process.env.MIX_* por import.meta.env.VITE_REVERB_*
              Porta padrão: 8080
  Passo 44. Adicionar optional chaining em error.response nas interceptors do Axios

FASE 13 — eventBus.js
  Passo 45. Substituir new Vue() por mitt:
              import mitt from 'mitt'; export const EventBus = mitt();

FASE 14 — utils/functions.js
  Passo 46. Substituir API_URL hardcoded por import.meta.env.VITE_API_URL
  Passo 47. Adicionar optional chaining em errors.response em axiosPost e axiosPatch

FASE 15 — app.js
  Passo 48. Converter window.Vue = require('vue').default para import { createApp } from 'vue'
  Passo 49. Converter Vuex 3 (new Vuex.Store) para Vuex 4 (createStore)
              Adicionar mutation setItem ao store
  Passo 50. Converter require('./bootstrap') para import './bootstrap'
  Passo 51. Converter todos os 35 Vue.component() para app.component()
              Converter cada require() correspondente para import estático
  Passo 52. Criar resources/js/utils/filters.js com as 7 funções de filtro exportadas
  Passo 53. Registrar filtros via app.config.globalProperties.$filters = { ...filters }
  Passo 54. Remover todos os Vue.filter() do app.js
  Passo 55. Converter new Vue({el:'#app', store}) para createApp + app.use(store) + app.mount('#app')

FASE 16 — COMPONENTES: BREAKING CHANGES POR ARQUIVO
  Passo 56. Table.vue:
              a) Separar v-for e v-if no thead e tbody com <template v-for> (mínimo 4 ocorrências)
              b) Converter 5 ocorrências de filtros para $filters.filterName(value)
              c) Corrigir v-else if para v-else-if
              d) Substituir this.$store.state.item = obj por this.$store.commit('setItem', obj)
  Passo 57. Dashboards.vue:
              a) Substituir this.$set() por atribuição direta (2 ocorrências)
  Passo 58. SystemSettings.vue:
              a) Separar v-for + v-if no loop principal com <template v-for>
              b) Separar v-for + v-if nos <optgroup> e <option> internos (2 ocorrências)
  Passo 59. EventDetailed.vue:
              a) Converter 2 filtros inline para $filters
              b) Reescrever a expressão de event_date_time (bug de precedência preexistente + filtro)
  Passo 60. Toast.vue:
              a) Remover this. das referências em templates (this.type → type)
  Passo 61. Paginate.vue:
              a) Converter filtro formatNextPrevButton para $filters.formatNextPrevButton(l.label)
  Passo 62. Account.vue, Classification.vue, EventAttributes.vue, Ids.vue,
              Llm.vue, Type.vue, Users.vue:
              a) Converter cada ocorrência de {{ value | filterName }} para $filters em cada arquivo
  Passo 63. Todos os 12 componentes com EventBus:
              a) Converter EventBus.$on para EventBus.on em mounted()
              b) Converter EventBus.$emit para EventBus.emit em methods
              c) Adicionar beforeUnmount() com EventBus.off() para cada listener
                 nos 7 consumidores: Classification, EventAttributes, Events,
                 Ids, Llm, Type, Users

FASE 17 — .env FINAL
  Passo 64. Adicionar ao .env:
              VITE_API_URL=http://localhost:8000
              VITE_REVERB_APP_KEY=...
              VITE_REVERB_APP_SECRET=...
              VITE_REVERB_APP_ID=...
              VITE_REVERB_HOST=localhost
              VITE_REVERB_PORT=8080
              VITE_REVERB_SCHEME=http

FASE 18 — BUILD E TESTES FINAIS
  Passo 65. npm run build (verificar sem erros de compilação)
  Passo 66. npm run dev (testar hot reload)
  Passo 67. Testar fluxo completo manualmente:
              - Login / Logout
              - Troca de senha forçada (fluxo 428 → /login/update-password)
              - Home com WebSocket (ingest via API + aparecimento em tempo real)
              - Eventos (paginação, busca, filtro por data)
              - Detalhe de evento (modal + nova aba)
              - Dashboards (gráficos chart.js, filtros customizados de event_attributes)
              - Usuários (CRUD completo + indicador de força de senha)
              - Classificações, Tipos, IDS, Atributos de Evento
              - Configurações do Sistema (YesNo, select timezone, picklist idioma)
              - Minha Conta
```

---

## Dependências Críticas e Riscos

| Risco | Severidade | Mitigação |
|---|---|---|
| `beyondcode/laravel-websockets` abandonado — sem suporte Laravel 13 | Alta | Migrar para Laravel Reverb |
| `tymon/jwt-auth` v1 incompatível com PHP 8.1+ | Alta | Migrar para v2.x |
| String shorthand de rotas removido (~45 rotas) | Alta | Converter para array syntax com use imports |
| `Kernel.php` removido | Alta | Migrar para bootstrap/app.php |
| Providers array em `config/app.php` removido | Alta | Migrar para bootstrap/providers.php |
| `Vue.filter` removido — 7 filtros em 15 componentes | Alta | Criar filters.js + globalProperties.$filters |
| `EventBus = new Vue()` inválido — 12 componentes afetados | Alta | Substituir por mitt |
| `v-if` + `v-for` no mesmo elemento — 4 componentes | Alta | Separar com template v-for |
| `this.$set()` removido (`Dashboards.vue`) | Alta | Atribuição direta reativa no Vue 3 |
| `Vue.component`, `Vue.use`, `new Vue({el})` globais removidos | Alta | Migrar para API de instância createApp |
| Laravel Mix → Vite | Média | Recriar configuração de build + atualizar Blade |
| `process.env.MIX_*` → `import.meta.env.VITE_*` | Média | Renomear em .env e bootstrap.js |
| Axios 0.21 → 1.x (error handling sem optional chaining) | Média | Adicionar ?. nos acessos a error.response |
| Mutação direta do Vuex state em `Table.vue` | Média | Criar mutation setItem no store |
| `v-else if` (sintaxe errada) em `Table.vue` | Média | Corrigir para v-else-if |
| `this.type` em template de `Toast.vue` | Média | Remover this. dos templates Vue 3 |
| `fruitcake/laravel-cors` e `fideloper/proxy` removidos | Média | Funcionalidade está disponível nativamente |
| `doctrine/dbal` removido | Baixa | Laravel 10+ faz column changes nativamente |
| Migrations sem sintaxe de classe anônima | Baixa | Funciona em ambas as versões |
| Listeners EventBus sem cleanup em beforeUnmount | Baixa | Adicionar off() nos 7 consumidores |

---

## Notas Finais

- Não existem testes automatizados no projeto (`tests/` contém apenas stubs). **Todo teste será manual.**
- A funcionalidade LLM tem rotas comentadas e código com retorno hardcoded — não bloqueia a migração, mas deve ser verificada depois quando for reativada.
- O bug de refresh de token (`POST /api/refresh` inexistente) permanece após a migração — não é introduzido nem resolvido por ela.
- `SeverityDashboard.vue` e `CategoriesDashboard.vue` já usam `beforeUnmount` (API Vue 3) — esses dois componentes estão prontos para Vue 3.
- `EventModal.vue` não tem `<script>` com lógica própria — sem breaking changes.
- `Login.vue` usa `fetch()` nativo (não Axios) — não é afetado pela migração do Axios.
