<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="logo-light.png">
    <img alt="Imora" src="logo-light.png" width="220">
  </picture>
</p>

<h1 align="center">Imora</h1>

<p align="center">
  Servicios para comunidades de propietarios y empresas en Madrid<br>
  <a href="https://imora.es">imora.es</a> · Desarrollado por <a href="https://github.com/NextAura-ES">NextAura</a>
</p>

---

**Imora** presta servicios de conserjería, limpieza, mantenimiento, jardinería, piscinas y control de accesos a
comunidades de propietarios y empresas de Madrid. Para trabajar usa una plataforma propia,
**«Imora, desarrollado por NextAura»**: un ERP para la oficina, la web pública con portal de clientes y
dos apps móviles, una para los vecinos y otra para el personal que trabaja en la calle.

### Qué hace la plataforma

- **ERP de oficina**: CRM (leads, campañas y lista de exclusión), clientes, presupuestos, pedidos y
  facturas con factura electrónica (Veri\*Factu, Facturae), servicios contratados con firma, compras,
  tesorería (remesas SEPA y conciliación), contabilidad PGC, stock, incidencias y empleo.
- **Comunidades de vecinos**: viviendas, vecinos, tablón de avisos, incidencias y llavero con
  cerraduras inteligentes Akiles.
- **Web pública y portal de clientes**: presupuesto en línea, blog, empleo y área privada de cada
  comunidad o empresa.
- **Apps móviles**: «Vecino Imora», para abrir el portal y comunicarse con la comunidad, y «Gestimora»,
  para fichar, consultar el cuadrante, rellenar partes, pedir vacaciones y pasar gastos.

### Repositorios

| Repositorio | Qué es | Tecnología |
| --- | --- | --- |
| [`imora`](https://github.com/Imora-ES/imora) | Documentación común: requisitos, arquitectura, entornos y guía de PRs | Markdown |
| [`imora-api`](https://github.com/Imora-ES/imora-api) | API del ERP: dominio, datos, reglas de negocio, colas y tiempo real | NestJS · PostgreSQL · Redis |
| [`imora-intranet`](https://github.com/Imora-ES/imora-intranet) | Intranet del equipo de Imora | Next.js · React |
| [`imora-web`](https://github.com/Imora-ES/imora-web) | Web pública imora.es y portal de clientes | Next.js · React |
| [`imora-app-vecinos`](https://github.com/Imora-ES/imora-app-vecinos) | App «Vecino Imora» (Android e iOS) | Expo · React Native |
| [`imora-app-empleados`](https://github.com/Imora-ES/imora-app-empleados) | App «Gestimora» del empleado (Android) | Expo · React Native |
| [`imora-roundcube`](https://github.com/Imora-ES/imora-roundcube) | Tema de Roundcube con la identidad de Imora | Less · Roundcube |

### Cómo empezar

La documentación de [`imora`](https://github.com/Imora-ES/imora) explica cómo levantar el entorno local,
cómo se organizan las ramas (`dev` → `main`) y qué se revisa en cada PR. Antes de subir nada se pasa la
CI completa en local.
