# ECLAT — Virtual Try-On Store (React)

A front-end only store built with **React 19 + Vite + Tailwind CSS v4 + react-router / react-router-dom 7.18**.
Products come from `public/js/products.json`.

## Run it

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # production build in /dist
npm run preview   # serve the build
```

## Pages (routes)

| Page | Route | Folder |
| --- | --- | --- |
| Home | `/` | `src/pages/Home` |
| Shop | `/shop` (`?q=`, `?cat=`, `?sort=`, `?tryon=1`) | `src/pages/Shop` |
| Category | `/category/:categoryId` | `src/pages/Category` |
| Single product | `/product/:productId` | `src/pages/SingleProduct` |
| Get the look | `/get-the-look` | `src/pages/GetTheLook` |
| Cart | `/cart` | `src/pages/Cart` |
| Checkout | `/checkout` | `src/pages/Checkout` |

Each page lives in its own folder. 


**Payment:** the shop takes **cash on delivery** only. Checkout asks for contact, address and delivery speed (the phone number is
required because the courier calls before delivery); there are no card fields. The order is kept in the browser (no server).

## Project structure

```
public/
  css/
  js/ 
  img/
src/
  App.jsx  
  index.css 
  main.jsx     

  components/      
  context/ 
  data/       
  hooks/        
  pages/       ( one folder per page )
  tryon/    
  utils/              

```


## Virtual try-on (GLB + face tracking)

Glasses, earrings and necklaces are **GLB 3D files** drawn on top of the live camera. Lipstick, blush and eye colour are drawn as colour on the face.
The code is in `src/tryon/` and is plugged into `src/components/TryOnStudio.jsx`.

**Used Tools** : installs (three, fiber, drei, MediaPipe )


