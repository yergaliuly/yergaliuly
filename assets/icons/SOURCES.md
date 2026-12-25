# Technology icon sources

The SVG artwork comes from [Devicon](https://github.com/devicons/devicon), pinned to commit `6a37858047b0e8d9c9c0e68f4a071fc410652e89`. The original four icons were downloaded on 2026-10-15; the eight Lab additions were fetched from the same revision on 2026-11-01. Original logo shapes and colors are preserved.

| Local file | Original source |
| --- | --- |
| `java.svg` | [java-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/java/java-original.svg) |
| `spring.svg` | [spring-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/spring/spring-original.svg) |
| `postgresql.svg` | [postgresql-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/postgresql/postgresql-original.svg) |
| `git.svg` | [git-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/git/git-original.svg) |
| `python.svg` | [python-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/python/python-original.svg) |
| `docker.svg` | [docker-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/docker/docker-original.svg) |
| `maven.svg` | [maven-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/maven/maven-original.svg) |
| `githubactions.svg` | [githubactions-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/githubactions/githubactions-original.svg) |
| `javascript.svg` | [javascript-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/javascript/javascript-original.svg) |
| `react.svg` | [react-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/react/react-original.svg) |
| `nodejs.svg` | [nodejs-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/nodejs/nodejs-original.svg) |
| `kotlin.svg` | [kotlin-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/kotlin/kotlin-original.svg) |
| `github.svg` | [github-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/github/github-original.svg) |
| `linkedin.svg` | [linkedin-original.svg](https://github.com/devicons/devicon/blob/6a37858047b0e8d9c9c0e68f4a071fc410652e89/icons/linkedin/linkedin-original.svg) |

The GitHub and LinkedIn originals were fetched from the same pinned revision on 2026-11-04 for the owner's requested social-link badges.

The Spring leaf identifies the Spring ecosystem; the README names the specific technology, Spring Boot, in readable text.

Devicon is distributed under the MIT License, copyright (c) 2015 konpa. Its unmodified license is included in [LICENSE](LICENSE).

Product names and logos belong to their respective owners and are used here to identify technologies. Their inclusion does not imply endorsement; Devicon's MIT license does not grant trademark rights.

## Derived technology cards

The standalone cards in `../tech/` embed the corresponding original Devicon SVG paths and colors unchanged, scaled within a nested SVG. The graphite background, border, purple accent, and readable technology label are local presentation additions:

| Card | Original local icon |
| --- | --- |
| `../tech/java.svg` | `java.svg` |
| `../tech/spring-boot.svg` | `spring.svg` |
| `../tech/postgresql.svg` | `postgresql.svg` |
| `../tech/git.svg` | `git.svg` |

The cards are self-contained vector files with no external images, scripts, or font downloads. The included [MIT license](LICENSE) also accompanies these derived copies.

## Stack chips

The chips in `../stack/` embed the original `java.svg`, `spring.svg`, `postgresql.svg`, `docker.svg`, `maven.svg`, `githubactions.svg` and `git.svg` artwork with unchanged paths and colors, scaled to 18 px. The background, border and label are local additions. The same [MIT license](LICENSE) applies to the embedded artwork.

## Future Lab toolkit panels

The four panels in `../lab/future/toolkit.svg`, `toolkit-mobile.svg`, `team-toolkit.svg` and `team-toolkit-mobile.svg` embed the eight core and four team-project icons listed above. The original inner SVG artwork, colors and gradients are retained; the nested viewport positions and scales each icon. Internal IDs and their references receive a per-icon prefix to prevent gradient and clip-path collisions between logos. Glass platforms, backgrounds and readable labels are original local presentation additions. Desktop panels use four columns and mobile panels use two. The same MIT license applies to the embedded Devicon artwork.

The accompanying hero and project illustrations are original local vector artwork. [Research and visual references](../../docs/superpowers/specs/2026-11-01-future-lab-design.md) informed the direction; no third-party profile assets or statistics were copied.
