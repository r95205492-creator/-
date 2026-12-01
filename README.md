name: build
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.11.1"
      - name: Unpack
        run: unzip -o portalmod.zip -d work
      - name: Build
        working-directory: work/portalmod
        run: gradle build --no-daemon
      - name: Save jar into repo
        run: |
          mkdir -p dist
          cp work/portalmod/build/libs/portalmod-1.0.0.jar dist/portalmod.jar
          git config user.name github-actions
          git config user.email actions@github.com
          git add dist/portalmod.jar
          git commit -m "Built jar" || true
          git push
