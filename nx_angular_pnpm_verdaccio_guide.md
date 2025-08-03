# Monorepo Angular + Nx + pnpm + Verdaccio teszt környezet

Ez a leírás létrehoz egy Nx alapú monorepo-t, Angular alkalmazással az `apps` mappában, library-kkel, pnpm workspace-szel és Verdaccio támogatással.

---

## 1. Új Nx monorepo létrehozása pnpm-mel

```bash
pnpm dlx create-nx-workspace@latest my-workspace --preset=empty --packageManager=pnpm
cd my-workspace
```

---

## 2. pnpm workspace konfiguráció

Hozz létre a gyökérben egy `pnpm-workspace.yaml` fájlt:

```yaml
packages:
  - apps/*
  - libs/*
```

---

## 3. Angular plugin telepítése Nx-hez

Ha Nx daemon hiba jelentkezik, előtte:

```bash
pnpm nx reset
```

Telepítés:

```bash
pnpm nx add @nx/angular
```

Alternatíva (daemon kihagyásával):

```bash
pnpm nx g @nx/angular:init --keepExistingVersions
```

---

## 4. Angular alkalmazás létrehozása az `apps` mappában

```bash
pnpm nx g @nx/angular:application --name=my-app --directory=apps/my-app
```

---

## 5. Library létrehozása

```bash
pnpm nx g @nx/angular:library my-lib
```

---

## 6. Library használata az alkalmazásban

Az `apps/my-app/src/app/app.module.ts` fájlban:

```ts
import { MyLibModule } from '@my-workspace/my-lib';
```

---

## 7. Csak a változott részek buildelése

```bash
pnpm nx affected:build
```

---

## 8. Changesets telepítése verziókezeléshez

```bash
pnpm dlx changeset init
```

Új verzióhoz:

```bash
pnpm changeset
pnpm changeset version
pnpm build
```

---

## 9. Publikálás Verdaccio-ra

```bash
pnpm publish --registry http://localhost:4873
```

Másik projektben tesztelés:

```bash
pnpm add @my-workspace/my-lib --registry http://localhost:4873
```
