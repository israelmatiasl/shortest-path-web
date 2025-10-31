# shortest-path-web

## Contenido relevante
- `src/main.ts` — punto de entrada de la aplicación (importa Bootstrap).
- `src/App.vue` — componente raíz.
- `src/components/InputForm.vue` — formulario principal: selecciona ubicación del accidente, depots, contiene el grafo inicial precargado y envía el payload al API.
- `src/components/GraphEditor.vue` — editor visual del grafo: agregar/eliminar nodos y aristas, cada nodo es colapsable.
- `src/components/ResultView.vue` — muestra el resultado retornado por el API.
- `env.d.ts` — declaraciones globales (shim para `.vue`).
- `tsconfig.app.json` — configuración TypeScript para la app.

## Requisitos
- Node.js (>= 16 recomendado)
- npm (o yarn/pnpm)

## Instalación

```bash
npm install
```

## Desarrollo

Levanta la app en modo desarrollo con recarga en caliente:

```bash
npm run dev
```

Abre http://localhost:5173 (o la URL que Vite indique) en tu navegador.

## Build (producción)

```bash
npm run build
```

El artefacto resultante queda en `dist/`.

## Type checking

Usamos `vue-tsc` para chequear tipos con SFCs (.vue):

```bash
npm run type-check
```

Si tu `package.json` no tiene el script:

```bash
npx vue-tsc --noEmit
```

Ejemplo de scripts recomendados en `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "type-check": "vue-tsc --noEmit"
  }
}
```

## Grafo precargado (datos iniciales)

El grafo inicial que trae la app (editable desde el GraphEditor) es:

```json
{
  "Miraflores": { "San Isidro": 7, "Barranco": 3 },
  "San Isidro": { "Miraflores": 7, "Lince": 4 },
  "Barranco": { "Miraflores": 3, "Surco": 5 },
  "Lince": { "San Isidro": 4, "Surco": 6 },
  "Surco": { "Barranco": 5, "Lince": 6, "Ate": 10 },
  "Ate": { "Surco": 10 }
}
```

Puedes agregar o eliminar nodos/aristas desde la UI. El payload enviado al endpoint será:

{
  "accidentLocation": "San Isidro",
  "depots": ["Miraflores","Ate"],
  "graph": { ...grafodata }
}

y el API debe retornar un objeto con la forma:
{
  "fromDepot": "Miraflores",
  "to": "San Isidro",
  "path": ["Miraflores","San Isidro"],
  "distance": 7
}