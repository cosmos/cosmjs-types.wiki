1. Clean and run code generator
   ```
   git clean -xdf \
     && git submodule init && git submodule update \
     && yarn install \
     && yarn codegen
   ```
2. Ensure all `src/*` changes are checked-in
3. `yarn build`
4. `export NEW_VERSION="0.2.0"`
5. `yarn version "$NEW_VERSION"`
6. `git add package.json .yarn/versions`
7. `git commit -m "Set version $NEW_VERSION"`
8. `git tag "v$NEW_VERSION"`
9. `npm publish` or `npm publish --tag next`
10. `git push && git push --tags`
