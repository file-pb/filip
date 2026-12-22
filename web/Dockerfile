# Web se staví ve dvou krocích: v prvním Next vyrobí statický export,
# ve druhém zůstane jen nginx a hotové soubory. Žádný Node v běhu —
# tahle stránka nic nepočítá, takže nemá co renderovat za běhu.
#
# POZOR na kontext: staví se z KOŘENE repozitáře, ne z web/.
#   docker build -f web/Dockerfile -t filip .
# Obraz potřebuje soubory z obou adresářů — zdroj z web/ a konfiguraci
# nginxu z deploy/ — takže kontext musí obsáhnout oba. První build v CI
# na tom spadl: cesty byly psané pro kontext web/ a `COPY package.json`
# soubor nenašel (9. 10. 2026).

FROM node:22-alpine AS build
WORKDIR /src

# Závislosti zvlášť, aby se vrstva nepřestavovala při každé změně textu.
COPY web/package.json web/package-lock.json ./
RUN npm ci

COPY web/ ./
# Základ absolutních adres se zapéká při buildu: canonical, hreflang
# a sitemap. Přechod na vlastní doménu je proto změna téhle proměnné
# a nové nasazení — nikde v obsahu host není.
ARG ZAKLADNI_URL=https://filip.klihovka.cz
ENV ZAKLADNI_URL=$ZAKLADNI_URL
# `next build` kontroluje typy, takže chybějící překlad **shodí build tady**.
RUN npm run build

# Připnuto i s otiskem, stejně jako rozcestník a přehled na platformě:
# `alpine` se posouvá s každým vydáním.
FROM nginx:1.30-alpine@sha256:83cc137be6094da4a311e2882a048eb15d463ff06250f4c05dd611d27468bdce AS runtime

# Z jakého commitu je tahle image. Servíruje se na /verze a nasazovací
# workflow podle toho pozná, že na produkci běží právě tenhle commit.
ARG VERZE=neznama

# Opravy OS balíčků, které základní obraz ještě nemá: 22. 12. 2026 měl
# busybox r31 se třemi HIGH, oprava r35 už byla v Alpine (sken V2,
# platform/docs/BEZPECNOST-DOHLED.md). Stojí za `ARG VERZE`, aby buildx
# nevzal vrstvu z cache a upgrade se pustil při každém buildu.
RUN apk upgrade --no-cache

COPY --from=build /src/out /usr/share/nginx/html
COPY deploy/nginx/default.conf /etc/nginx/conf.d/default.conf

# Táž hodnota i v prostředí kontejneru (bod 7 kontraktu platformy): `/verze`
# ji vydá jen tomu, kdo se zeptá přes HTTP, zatímco přehled platformy ji
# čte z `docker inspect`, kde `ARG` po buildu nezůstane. Až za oběma `COPY`,
# aby měnící se hodnota neshazovala jejich vrstvy z cache.
ENV VERZE=$VERZE

# /verze jako obyčejný soubor — nginx ho vydá a nic se nemusí šablonovat.
RUN printf '{"verze":"%s"}\n' "$VERZE" > /usr/share/nginx/html/verze

# Bez roota (S2, 22. 12. 2026): master nginxu jinak běží jako root. Image
# má uživatele `nginx` (101); stačí mu dát mezipaměť, adresář konfigurace
# (šablony se do něj rozbalují při startu) a pid mimo /run. Port 8080
# root nepotřebuje.
RUN sed -i -e '/^user /d' -e 's,^pid .*,pid /tmp/nginx.pid;,' /etc/nginx/nginx.conf \
 && chown -R nginx:nginx /var/cache/nginx /etc/nginx/conf.d
USER nginx

EXPOSE 8080

# Kontrakt platformy chce /health. Tady ho obsluhuje nginx přímo, takže
# kontrola zdraví ověřuje, že server naslouchá a má konfiguraci — víc
# u statiky ověřit nejde a předstírat to nebudu.
HEALTHCHECK --interval=15s --timeout=3s --start-period=5s \
  CMD wget -qO- http://127.0.0.1:8080/health/ready || exit 1
