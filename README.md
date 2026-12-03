# MedAxis user documentation

MedAxis is a workspace for importing, validating, analysing and reporting on healthcare data.

## Get started

Visit [MedAxis](https://medaxis-six.vercel.app/) and sign in with the account your institution already uses. Only create a workspace if your institution needs a new one. In the public evaluation environment, use synthetic records.

## Install on Windows

1. Open [Windows releases](https://github.com/Abbey055/medaxis-releases/releases).
2. Download the x64 EXE for a normal installation or ask your IT team to deploy the MSI.
3. Compare the installer with SHA256SUMS.txt and follow your institution’s installation policy. Windows may warn about an unsigned installer.
4. Open MedAxis from the Start Menu and connect your existing account. The current public desktop release needs an internet connection to open the institution’s workspace.

## Import, process and analyse

Choose **Data → Upload Dataset**, select your CSV or Excel file, and review the detected fields. Choose System Processing for automated checks or Manual Processing to review the configuration. Review the quality report and approve the records you intend to use. **Analytics** and **Ask MedAxis** work with approved data. Use **Model** to define how related datasets are linked.

## Reports and troubleshooting

Open **Reports**, choose an approved data source and calculation, and preview the results before saving or exporting. When an import is blocked, review the quality report for invalid values, missing information or duplicates. For a connection issue, check networking and reopen the app or use Retry. For questions, email ssenkubugeabbey055@gmail.com with the app version and a description using synthetic examples.