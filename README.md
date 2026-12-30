# Vancouver Top Media

The website of Vancouver Top Media: commercial video production in Vancouver and British Columbia, with web development, full-stack development, photography and printing services. English and French.

Live address: https://vancouvertopmedia.ca

## What is here

The finished website, ready to serve as it is: plain HTML, CSS and JavaScript, with no server code and no database.

| Folder or file | What it holds |
| --- | --- |
| `index.html`, `fr/index.html` | English and French homepages |
| `services/`, `fr/services/` | The five core services and the specialist services beneath them |
| `production-brief/`, `fr/plan-de-production/` | One film worked out in full, from the idea to the files |
| `industries/`, `fr/industries/` | Twenty-seven industries |
| `vancouver/`, `fr/vancouver/` | Districts, municipalities and the province |
| `contact/`, `fr/contact/` | The enquiry and nine detailed forms |
| `assets/` | Styles, scripts, fonts and the search index. File names carry a hash and change when their content does |
| `media/` | Photographs in web sizes (AVIF and WebP) |
| `sitemap.xml`, `robots.txt`, `llms.txt`, `CNAME`, `.nojekyll`, `_headers` | For search engines and the host |

Every English page has a French twin, and each names the other.

## The five core services

| | English | French |
| --- | --- | --- |
| 01 | [Video production](https://vancouvertopmedia.ca/services/video-production/) | [Production vidéo](https://vancouvertopmedia.ca/fr/services/production-video/) |
| 02 | [Web development](https://vancouvertopmedia.ca/services/enterprise-web-development/) | [Développement Web](https://vancouvertopmedia.ca/fr/services/developpement-web-entreprise/) |
| 03 | [Full-stack development](https://vancouvertopmedia.ca/services/full-stack-development/) | [Développement Web full stack](https://vancouvertopmedia.ca/fr/services/developpement-web-full-stack/) |
| 04 | [Photography](https://vancouvertopmedia.ca/services/commercial-photography/) | [Photographie](https://vancouvertopmedia.ca/fr/services/photographie-commerciale/) |
| 05 | [Printing services](https://vancouvertopmedia.ca/services/commercial-print-production/) | [Services d’impression](https://vancouvertopmedia.ca/fr/services/production-imprimes-commerciaux/) |

## How it is built

These pages are made by a Node script (`node vtm/build.mjs`) in a separate source folder, checked there page by page, then copied here. Do not edit a page by hand: the next build would replace it. Change the source, rebuild and copy the result.

To look at the site on your own computer, run `python3 -m http.server` in this folder and open `http://localhost:8000`.

## What is not here

The source of the pages, the original photographs, and anything sent through a form. No form answer is stored on the website: the enquiry writes a message that the visitor sends from their own email. There are no keys, passwords or analytics identifiers in this repository, and none should be added.
