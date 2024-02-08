- [I. Ajout du sous-module dans le répertoire](https://github.com/Landanger/Landanger-Lib#i-ajout-du-sous-module-dans-le-r%C3%A9pertoire)
- [II. Mise en place dans Visual Studio](https://github.com/Landanger/Landanger-Lib#ii-mise-en-place-dans-visual-studio)
  - [Ajout du dossier](https://github.com/Landanger/Landanger-Lib#ii-mise-en-place-dans-visual-studio)
  - [Configuration des Exportations de fichiers](https://github.com/Landanger/Landanger-Lib#configuration-des-exportations-de-fichiers)
  - [Configuration des assets](https://github.com/Landanger/Landanger-Lib#configuration-des-assets)

## I. Ajout du sous-module dans le répertoire

1. Se rendre dans le répertoire de votre projet Visual Studio au niveau du fichier Solution `.sln`
2. Ouvrir un terminal et tapez la commande suivante : 

```sh
git submodule add "https://github.com/Landanger/Landanger-Lib.git" "src/Library"
```

> - Si vous n'avez pas Git d'installé : [installation](https://git-scm.com/book/fr/v2/D%C3%A9marrage-rapide-Installation-de-Git)
> - `src/Library` représente le chemin ou sera installé la librairie, depuis l'endroit ou vous avez ouvert le terminal (au niveau du `.sln`)

---

## II. Mise en place dans Visual Studio

### Ajout du dossier

1. Une fois le sous-module ajouté, ouvrez la solution dans Visual Studio, et actualisez l'explorateur de solutions en appuyant sur le bouton `Afficher tous les fichiers`,
cela fera apparaître le dossier `Library` en pointillé.

<p align="center"><img src="https://user-images.githubusercontent.com/49886317/202451883-eb401695-0252-48b6-ad6e-27ec07cf36ff.png"></p>

2. Par la suite, faites un clic droit sur le dossier et faites `Inclure dans le projet`  
<p align="center"><img src="https://user-images.githubusercontent.com/49886317/202452221-19588130-818b-442d-920d-b3eb83d10e4f.png"></p>

### Configuration des Exportations de fichiers
La librairie apporte certains fichiers qui peuvent être utilisé sans pourtant être compilé dans le programme, ces derniers doivent être importés dans le répetoire final de 
compilation pour pouvoir les importer lorsque le programme tourne.

1. Dans Visual Studio, faites un clic droit sur votre projet et tout en bas du menu déroulant, sélectionnez `Propriétés`
<p align="center"><img src="https://user-images.githubusercontent.com/49886317/202459209-61c3b7b0-3ec4-431c-bfd1-0856faee99dd.png"></p>


2. Une fois sur la page des propriétés du projet, rendez vous dans `Build > Événements` 
<p align="center"><img src="https://user-images.githubusercontent.com/49886317/202457601-68dabc59-7d7d-4b94-9826-c2597743d1b4.png"></p>

3. Dans l'encart des `Événements post-build` ajouter le code suivant:
```sh
Xcopy /E /Y "$(SolutionDir)src\Library\Files" "$(TargetDir)Files\"
```
> Ce code sert à copier les fichiers présents dans `src/Library/Files/` vers `src/bin/Debug/Files/`

### Configuration des assets

1. Dans Visual Studio faites un clic droit sur le fichier `src/Library/Resources.resx` et faites `Propriétés`

2. Dans la catégorie `Espace de noms de l'outil personnalisé`, ajoutez ceci: `Library.Properties`

3. Le code suivant devrait apparaître dans votre `.csproj`:

```xml
<Import Project="Library/Library.targets" />

	<PropertyGroup>
		<SolutionDir>$(MSBuildThisFileDirectory)</SolutionDir>
	</PropertyGroup>

	<Target Name="PostBuild" AfterTargets="PostBuildEventLibrary">
		<Exec Command="Xcopy /E /Y &quot;$(SolutionDir)src\Library\Files&quot; &quot;$(TargetDir)Files\&quot;" />
	</Target>
	

	<ItemGroup>
	  <Compile Update="Library\Properties\Resources.Designer.cs">
	    <DesignTime>True</DesignTime>
	    <AutoGen>True</AutoGen>
	    <DependentUpon>Resources.resx</DependentUpon>
	  </Compile>
	</ItemGroup>
```

Et voilà! la librairie est correctement mise en place, vous pouvez y accéder depuis n'importe quel fichier de votre projet en utilisant `using Library;` en début de fichier.