# NeoGadgets

NeoGadgets est une bibliothèque de gadgets personnalisés pour PureBasic, entièrement dessinés dans un `CanvasGadget()`, avec une API volontairement proche des gadgets natifs PureBasic.

Le projet cible en priorité Windows, Unicode et x64, avec deux modes d'utilisation :

- mode source via `include/NeoGadgets.pbi`
- mode DLL via `#NG_USE_DLL = #True`

## Points forts

- moteur Canvas unique et thémable
- nombreux gadgets UI et de composition
- graphes multi-courbes et chandelier
- exemples isolés par gadget
- documentation HTML Help compatible CHM

## Structure du dépôt

- `src/` : moteur, API publique et widgets
- `include/` : include public `NeoGadgets.pbi`
- `demo/` : demo principale et exemples isolés
- `docs/` : documentation, checklist et sources CHM
- `build/` : emplacement recommandé pour les artefacts générés localement

## Démarrage rapide

```purebasic
XIncludeFile "../include/NeoGadgets.pbi"

Enumeration
  #Window
  #Canvas
EndEnumeration

OpenWindow(#Window, 0, 0, 900, 600, "NeoGadgets", #PB_Window_SystemMenu | #PB_Window_ScreenCentered)
CanvasGadget(#Canvas, 0, 0, 900, 600, #PB_Canvas_Keyboard)

NG_Open(#Canvas)
NG_SetTheme(#NG_Theme_Dark)

NG_ButtonGadget(1, 20, 20, 140, 36, "Ajouter")
NG_CheckBoxGadget(2, 20, 70, 220, 28, "Mode expert")
NG_ProgressBarGadget(3, 20, 120, 250, 24, 0, 100)
NG_SetGadgetState(3, 65)
NG_Redraw()
```

## Build

### Mode source

- ouvrir un exemple où votre projet PureBasic
- inclure `include/NeoGadgets.pbi`
- compiler en Unicode, de préférence en x64

### Mode DLL

- ouvrir `src/NeoGadgets.pb`
- compiler en DLL Windows Unicode
- sortir le binaire dans `build/NeoGadgets.dll`
- dans le projet utilisateur :

```purebasic
#NG_USE_DLL = #True
#NG_DLL_Path = "build/NeoGadgets.dll"
XIncludeFile "../include/NeoGadgets.pbi"
```

## Documentation

- vue d'ensemble : `docs/README.md`
- catalogue rapide : `docs/GADGETS.md`
- checklist de livraison : `docs/RELEASE_CHECKLIST.md`
- sources HTML Help : `docs/chm/`

## Exemples

Les exemples sont dans `demo/examples/` et couvrent les gadgets individuellement où par familles proches.

Le fichier `demo/Demo.pb` propose une vitrine plus complète du projet.

## Publication GitHub

Le dépôt est pense pour versionner le code source, les exemples et les sources de documentation.

Les artefacts générés localement ne doivent pas être commits :

- DLL
- executables de demo
- fichier `.chm` compilé
- sorties temporaires PureBasic

## Licence

Aucune licence n'est encore declaree dans ce dépôt. Avant publication publique, il est recommandé d'ajouter un fichier `LICENSE` adapte à votre mode de distribution.

