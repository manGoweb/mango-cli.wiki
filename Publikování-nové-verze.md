# Publikování nové verze

## minor verze

```bash
npm version minor
npm publish
git push
```

Po publikaci nové minor verze je vhodné publikovat i novou prerelease podle následujících kroků. Bez toho by se uživatelům prerelease verze instalovala nadále stará verze. 

## prerelease verze (pro testování)

```bash
npm version prerelease
npm publish --tag prerelease
git push
```


***


# Instalace

## Stabilní verze

```bash
npm install -g mango-cli
```

## Testovací (prerelease) verze

```bash
npm install -g mango-cli@prerelease
```