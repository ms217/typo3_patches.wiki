Welcome to the typo3_patches wiki!

# How to apply the patches to your TYPO3 Installation:
<br>
<br>
**1. Checkout the typo3_patches repository or download the repo as a tar/zip ball and extract it afterwards.**
 <br> <br>
Example:

 `cd ~
 `
 <br>
 `git clone https://github.com/ms217/typo3_patches.git
 `
<br>
<br>
**2. Switch into your root directory of your TYPO3 installation**
 <br>
 <br>
**3. Last step: Apply the patches**

Examples:

  `
  Loop: `
  <br>
<br>
  ` for i in $(ls ~/typo3_patches/4.5/*.diff); do patch -p1 < $i ; done
  `

`
  Single:
`
<br>
`    patch -p1 < ~/typo3_patches/4.5/cve-2016-5091.diff
`

<br>
<br>
<br>
In case that a patch is showing unwanted side-effects you can of course revert any applied patch.

Example:
`
patch -R -p1 < ~/typo3_patches/4.5/cve-2016-5091.diff
`