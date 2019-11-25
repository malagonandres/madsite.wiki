# Service worker

In the root of the project

`ng add @angular/pwa --project *project-name*`

All done! Angular made all the configurations.

I recommend user this web [app-manifest](https://app-manifest.firebaseapp.com/) to update the manifest and icons

In the ngsw-config.json we can add dataGroups

```

"dataGroups": [
    {
      "name": "FirebaseAPI",
      "urls": ["<url>/**"],
      "cacheConfig": {
        "strategy": "performance",
        "maxAge": "2h",
        "maxSize": 100,
        "timeout": "5s"
      }
    }
  ]

```

