1. Close all issues in the release milestone
2. Test all examples in the ExampleBrowser
3. Create `release/v#.#.#` branch
4. Test beta NuGet packages for each platform
5. Merge to `master` and add a tag `v#.#.#`
6. Build by tag
7. Publish packages to NuGet
8. Merge back to `develop`
9. Update documentation and web page

<!--
- https://v8.dev/docs/release-process
- https://github.com/google/earthenterprise/wiki/Development:-Release-Process
- https://github.com/jquery/jquery/wiki/Release-process
-->