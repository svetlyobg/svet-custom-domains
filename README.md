# svet-custom-domains

![License](https://img.shields.io/github/license/svetlyobg/svet-custom-domains)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/svet-custom-domains)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/svet-custom-domains)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/svet-custom-domains)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/svet-custom-domains)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/svet-custom-domains)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

Лична колекция от списъци за блокиране на нежелани рекламни, проследяващи (tracker), pop-up и други домейни и IP адреси.

### Файлове в хранилището

| Файл | Формат | Описание |
| --- | --- | --- |
| `ads-domains` | Един домейн на ред | Списък с домейни за DNS блокери (напр. Pi-hole, AdGuard Home). |
| `ads-IPs` | Един IPv4 адрес на ред | Списък с IP адреси за защитни стени (firewall) или IP блоклисти. |
| `hosts-file` | `0.0.0.0 <хост>` | Списък във формат за системен `hosts` файл или инструменти, поддържащи hosts блоклисти. |

### Употреба

#### Pi-hole / AdGuard Home (по URL)

Добавете директните raw адреси като външен списък за блокиране:

- Домейни:
  ```text
  https://raw.githubusercontent.com/svetlyobg/svet-custom-domains/master/ads-domains
  ```
- Hosts формат:
  ```text
  https://raw.githubusercontent.com/svetlyobg/svet-custom-domains/master/hosts-file
  ```
- IP адреси (за защитна стена / маршрутизатор):
  ```text
  https://raw.githubusercontent.com/svetlyobg/svet-custom-domains/master/ads-IPs
  ```

#### Локален `hosts` файл

Можете да добавите съдържанието на `hosts-file` към системния `hosts` файл:

- **Windows:** `C:\Windows\System32\drivers\etc\hosts`
- **Linux / macOS:** `/etc/hosts`

### Предупреждения

- Прегледайте списъците преди да ги приложите — те отразяват лични предпочитания за блокиране и включват широко използвани домейни като `google-analytics.com` и `yandex.ru`, което може да повлияе на сайтове или услуги, които използвате.
- Файловете `ads-domains`, `ads-IPs` и `hosts-file` се поддържат отделно и не се синхронизират автоматично помежду си.

### Лиценз

Разпространява се под [MIT лиценз](LICENSE).

---

## English

A personal collection of custom blocklists for unwanted ad, tracker, pop-up, and other domains and IP addresses.

### Repository Files

| File | Format | Description |
| --- | --- | --- |
| `ads-domains` | One domain per line | Plain domain list for DNS blockers (e.g., Pi-hole, AdGuard Home). |
| `ads-IPs` | One IPv4 address per line | Plain IP address list for firewall rules or IP blocklists. |
| `hosts-file` | `0.0.0.0 <host>` | Blocklist in `hosts`-file format for system hosts files or hosts-compatible blockers. |

### Usage

#### Pi-hole / AdGuard Home (via URL)

Add the raw file URLs as a custom blocklist source:

- Domains:
  ```text
  https://raw.githubusercontent.com/svetlyobg/svet-custom-domains/master/ads-domains
  ```
- Hosts format:
  ```text
  https://raw.githubusercontent.com/svetlyobg/svet-custom-domains/master/hosts-file
  ```
- IP addresses (for firewall / router blocklists):
  ```text
  https://raw.githubusercontent.com/svetlyobg/svet-custom-domains/master/ads-IPs
  ```

#### Local `hosts` File

You can append the entries from `hosts-file` to your system `hosts` file:

- **Windows:** `C:\Windows\System32\drivers\etc\hosts`
- **Linux / macOS:** `/etc/hosts`

### Warnings

- Review the lists before applying them — they reflect personal blocking preferences and include widely used domains such as `google-analytics.com` and `yandex.ru`, which may affect sites or services you rely on.
- `ads-domains`, `ads-IPs`, and `hosts-file` are maintained separately and are not automatically synchronized with one another.

### License

Licensed under the [MIT License](LICENSE).
