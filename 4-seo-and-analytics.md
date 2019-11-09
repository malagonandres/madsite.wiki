# SEO and analytics

add this code in the index.html inside the header

```
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag() { dataLayer.push(arguments); }
    gtag('js', new Date());
  </script>
```

Create a service

```
ng g s core/service/seo
```


Add this code

```

import { Injectable, Inject, PLATFORM_ID } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';
import { Meta, Title } from '@angular/platform-browser';
import { Router, NavigationEnd } from '@angular/router';
import { filter, tap } from 'rxjs/operators';

import { environment } from 'src/environments/environment';
import { METADATA, METADATA_PAGES } from 'src/environments/metadata';

declare var gtag;

export interface ISeo {
  title: string;
  description: string;
  slug: string;
  image?: string;
  keywords?: string;
}

@Injectable({
  providedIn: 'root'
})
export class SeoService {
  constructor(
    @Inject(PLATFORM_ID) private platformId: any,
    private meta: Meta,
    private title: Title,
    private router: Router
  ) {
   this.initAnalytics();
  }

  private initAnalytics(): void {
     if (isPlatformBrowser(this.platformId)) {
       const script = document.createElement('script');
       script.async = true;
       script.src =
         'https://www.googletagmanager.com/gtag/js?id=' +
         environment.googleAnalyticsId;
       document.head.prepend(script);
     }
  }

  public setSeoHeaders(): void {
    const navEndEvents$ = this.router.events.pipe(
      filter(event => event instanceof NavigationEnd),
      tap((event: NavigationEnd) => this.setGoogleAnalytics(event)),
      tap((event: NavigationEnd) =>
        this.generateTag(this.getSeoData(event.url))
      )
    );

    navEndEvents$.subscribe();
  }

  private generateTag(config?: ISeo): void {
    config = {
      title: METADATA.TITLE,
      description: METADATA.DESCRIPTION,
      image: METADATA.IMAGE,
      keywords: METADATA.KEYWORDS,
      slug: METADATA.SLUG,
      ...config
    };

    this.title.setTitle(config.title);

    this.meta.updateTag({ name: 'author', content: METADATA.AUTHOR });
    this.meta.updateTag({ name: 'description', content: config.description });
    this.meta.updateTag({ name: 'keywords', content: config.keywords });

    this.meta.updateTag({ name: 'twitter:card', content: 'summary' });
    this.meta.updateTag({ name: 'twitter:side', content: METADATA.TWITTER });
    this.meta.updateTag({ name: 'twitter:title', content: config.title });
    this.meta.updateTag({
      name: 'twitter:description',
      content: config.description
    });
    this.meta.updateTag({ name: 'twitter:image', content: config.image });

    this.meta.updateTag({ name: 'og:type', content: 'article' });
    this.meta.updateTag({ name: 'og:side_name', content: METADATA.SITE });
    this.meta.updateTag({ name: 'og:title', content: config.title });
    this.meta.updateTag({
      name: 'og:description',
      content: config.description
    });
    this.meta.updateTag({ name: 'og:image', content: config.image });
    this.meta.updateTag({
      name: 'og:url',
      content: `${environment.domain}/${config.slug}`
    });
  }

  private getSeoData(url: string): ISeo {
    const data = METADATA_PAGES;
    return data.find(d => d.slug === url);
  }

  private setGoogleAnalytics(event: NavigationEnd): void {
    if (isPlatformBrowser(this.platformId) && environment.googleAnalyticsId) {
      gtag('config', environment.googleAnalyticsId, {
        page_path: event.urlAfterRedirects
      });
    }
  }
}

```

create a file into de folder environments named metadata.ts

```
export const METADATA = {
  TITLE: 'Madness Goods',
  DESCRIPTION: 'Madness website',
  SLUG: '',
  IMAGE: '',
  KEYWORDS: 'madness, goods',
  AUTHOR: 'Mario Malagon',
  TWITTER: '@madnessgoods',
  SITE: 'In Madness',
  DOMAIN: 'inmadness.com'
};

export const METADATA_PAGES = [
  {
    title: 'Home title AMAZING',
    description: 'Madness goods test web site for testing new tech',
    slug: '/home'
  },
  {
    title: 'Contact title INCREDIBLE',
    description: 'Description contact.',
    slug: '/contact'
  },
  {
    title: 'Projects title MADNESS',
    description: 'Description projects.',
    slug: '/projects'
  }
];


```


Finally add in develop

```
{
  ...
  title: 'in madness ;P',
  domain: 'inmadness.com',
  googleAnalyticsId: 'XXXXXXXX'
}
```