[![theme badge](https://img.shields.io/badge/ELIXIR%20toolkit%20theme-jekyll-blue?color=0d6efd)](https://github.com/ELIXIR-Belgium/elixir-toolkit-theme)

# REWIRE Trainings

Open training materials of the REWIRE project, published as a website with the [ELIXIR Toolkit Theme](https://elixir-belgium.github.io/elixir-toolkit-theme) (ETT). The setup follows [REWIRE Blueprints](https://github.com/REWIRE-hub/Blueprints).

## Structure

- `index.md`: landing page
- `pages/`: content pages (one Markdown file per page)
- `_data/topnav.yml`, `_data/sidebars/main.yml`, `_data/footer.yml`: navigation
- `_data/CONTRIBUTORS.yml`: contributors referenced in page metadata
- `_sass/`: custom styling
- `assets/img/`: logo and favicons

## Deployment

The site is built and deployed by GitHub Actions (`.github/workflows/jekyll.yml`) on every push to `main`. In the repository settings, go to Settings > Pages and select GitHub Actions as the source.

## Theme documentation

- [Navigation structures](https://elixir-belgium.github.io/elixir-toolkit-theme/navigation_structures)
- [Configuring the theme](https://elixir-belgium.github.io/elixir-toolkit-theme/configuring_theme)
- [Page mechanics](https://elixir-belgium.github.io/elixir-toolkit-theme/page_mechanics)
- [Custom branding](https://elixir-belgium.github.io/elixir-toolkit-theme/custom_branding)

## License

See [LICENSE](LICENSE): content under CC BY 4.0, metadata under CC0, software under MIT.
