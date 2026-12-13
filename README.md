<h1 align="center">Schr Dinger Maestro - Molecular Modeling and Simulation Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Schr Dinger Maestro - molecular modeling, docking, binding free energy, MD simulation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Schr Dinger Maestro on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Download for Windows 10/11</h2>

<p align="center">
  <a href="https://elijahdev33.github.io/schr-dinger-maestro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Schr Dinger Maestro

Schrödinger Maestro is a molecular modeling and simulation platform from Schrödinger, LLC, used by computational chemistry and structure-based drug discovery teams. It provides a unified graphical workspace for building molecules, preparing proteins, running docking and molecular dynamics, and executing binding free energy calculations.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 4-core x86-64 | 8-core or higher x86-64 |
| RAM | 8 GB | 32 GB or higher |
| GPU | OpenGL 3.3 capable | Dedicated GPU with OpenGL 4.5 |
| Storage | 20 GB free | 100 GB SSD for project data |
| License | Active Schrödinger license and FlexNet server access | Named-user license with compute cluster access |

## Recipes

### Recipe 1: Build a ligand from a SMILES string

Create a 3D ligand structure directly from a SMILES input for downstream docking.

1. Open the **Build** panel from the main toolbar.
2. Paste the SMILES into the **SMILES** field and click **Build**.
3. Use **Edit > LigPrep** to generate protonation states and stereoisomers.
4. Save the prepared ligands to a `.mae` or `.sdf` file in the project table.

**Gotcha:** LigPrep discards undefined stereocenters unless you enable the retained chiralities option explicitly.

### Recipe 2: Prepare a protein structure for docking

Convert a raw PDB file into a docking-ready receptor with hydrogens and charges.

1. Load the PDB with **File > Import Structures**.
2. Launch the **Protein Preparation Wizard** from the Workflows menu.
3. Run **Preprocess**, review missing residues and alternate locations, then **Optimize** and **Minimize**.
4. Finish with **Receptor Grid Generation** and pick the binding site from a co-crystallized ligand.
​
**Gotcha:** Waters and metal ions are stripped by default, so re-add structural metals before generation if the pocket depends on them.

### Recipe 3: Run a docking screen with Glide

Dock a prepared ligand library into a receptor grid and score the poses.

1. Open **Tasks > Docking > Glide Docking**.
2. Select the receptor grid and the ligand library from the project table.
3. Choose a precision mode, then set the number of poses per ligand.
4. Click **Run** and review the docking score table when the job finishes.

**Gotcha:** Grid files are tightly coupled to receptor coordinates, so regenerate the grid after any receptor minimization.
​
### Recipe 4: Set up a molecular dynamics simulation

Launch a Desmond MD job on a solvated protein-ligand complex.

1. Open **Tasks > Desmond > System Builder** and choose SPC or TIP4P water.
2. Add counterions and place the box with a buffer of at least 10 Angstrom.
3. Open the **Desmond MD** panel, set ensemble and simulation time, then select the host or local cluster.
4. Submit the job and monitor the trajectory in Maestro as it advances.

**Gotcha:** Undersized boxes cause periodic boundary artifacts, so keep the buffer generous around the ligand.

### Recipe 5: Calculate binding free energy with FEP+

Estimate relative binding free energies for a series of related compounds.

1. Build an FEP+ map in **Tasks > Binding Free Energy > FEP+**.
2. Align the ligand series and confirm the perturbation network.
3. Assign the receptor and set the simulation protocol in the FEP+ panel.
4. Submit the job to the cluster and inspect the predicted delta delta G values.

**Gotcha:** Poor map connectivity leaves edge ligands without predictions, so add intermediate perturbations to bridge cycles.

### Recipe 6: Export a project for sharing

Package structures, job results, and settings into a portable project archive.

1. Open **Project > Save Project As** to write the `.prjzip` archive.
2. Use **Project Table > Export** to save structures as SDF, PDB, or CSV.
3. Verify that the archive opens cleanly on a second machine.

**Gotcha:** Absolute paths inside job inputs break after transfer, so re-point to local files before sharing.

## FAQ

### How do I change the job submission host for compute jobs?

Open **Edit > Preferences > Jobs** and add or edit a host entry. Set the queue type, scratch directory, and scheduler template, then test the connection before submitting work.
​
### Why does the Protein Preparation Wizard flag missing atoms?

The PDB file lacks coordinates for some residues, often loops or side chains. The wizard reports these gaps, and you can accept the prime-side chain repair or fix the source structure.

### Can I run Maestro jobs on a remote Linux cluster from Windows?
​
Yes, via the Job Control panel or command-line submission to a configured queue. The client sends inputs, the cluster executes, and results return to the local project table.

### What file formats can Maestro import?

Maestro imports PDB, SDF, MOL2, SMILES, CSV, and native `.mae` files. Exports include the same formats plus CSV and `.prjzip` project archives.

## Notes

Schrödinger, Maestro, Glide, Desmond, LigPrep, and FEP+ are trademarks or registered trademarks of Schrödinger, LLC. This page describes the Windows build of the Maestro platform. Feature availability and licensing may vary by installed release and contract.

<!-- m:965b198c29 -->
