# Chem Calc X

Chem Calc X is a beginner-friendly chemistry calculator for students. It is a static website that runs without a build step or backend service.

The expo dashboard includes a searchable, interactive 118-element periodic table. Selecting an element shows its atomic number and relative atomic mass; **Use in calculator** loads its symbol into the molar-mass tool. Values follow the [IUPAC periodic table](https://iupac.org/what-we-do/periodic-table-of-elements/); bracketed values are representative isotope mass numbers for elements without a standard atomic weight.

## Guided problem types

- Molar mass and molecular weight
- Mass to moles
- Molar concentration and dilution
- Chemical equation balancing
- Reaction stoichiometry and limiting reactant / theoretical yield
- Moles to particles and particles to moles
- Ideal gas law
- Percent composition and empirical formula
- Strong acid/base pH approximation
- Percent yield and density

Each result shows the formula used, why it applies, the step-by-step arithmetic, and historical credit with a source link. When a formula has no single recognized discoverer, the site says so rather than guessing.

The offline site covers common school-level numerical problems. It does not interpret every free-text chemistry question or solve every advanced topic, such as reaction mechanisms, equilibrium, or open-ended lab analysis.

## GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes after pushes to `main` or `master`. In the repository, open **Settings → Pages** and select **GitHub Actions** as the publishing source. GitHub displays the public link in the Pages settings after deployment.
