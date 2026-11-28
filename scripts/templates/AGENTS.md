# {{DRUPAL_PROJECT}} Project

## Overview

- {{DRUPAL_PROJECT}} project managed with Composer and Lando.
- Web root: `web/`
- PHP dependencies: `vendor/`
- Drupal configuration: `config/sync/`

## Project Structure

- Custom modules: `web/modules/custom/`
- Custom themes: `web/themes/custom/`
- Drupal core: `web/core/`

## Development Guidelines

- Follow Drupal coding standards and APIs.
- Use dependency injection and respect cache metadata.
- Use configuration management for deployable settings.
- Never modify Drupal core or contributed modules directly.
- Use Composer to manage PHP dependencies.

## Commands

- Run project commands inside Lando:
  - Drush: `lando drush <command>`
  - Composer: `lando composer <command>`
  - PHP: `lando php <command>`
- Always invoke Drush with `lando drush`, including for one-off commands and PHP evaluations. Do not run Drush through `docker exec`, `lando exec`, a container shell, or `vendor/bin/drush` directly, even if those alternatives are already approved. If Lando is blocked by sandbox or permission restrictions, request the required approval instead of switching wrappers.
- Use `lando exec <service> -- <command>` only when a command must run on a specific service.

## Safety

- Never commit credentials or secrets.
- Do not execute destructive database operations without approval.
- Do not overwrite existing configuration without checking its impact.
