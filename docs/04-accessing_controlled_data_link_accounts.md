


# Linking Your NIH Account {#linking-nih-account}

Many researchers are interested in accessing controlled data that is indexed or stored on AnVIL. This might include data from consortia like [the Genotype-Tissue Expression (GTEx) project](https://gtexportal.org/home/), [the GREGoR Consortium (Genomics Research to Elucidate the Genetics of Rare diseases)](https://gregorconsortium.org/data), or [the Human Pangenome Reference Consortium](https://humanpangenome.org/), to name a few. You might also want to transfer controlled data from the [database of Genotypes and Phenotypes (dbGaP)](https://dbgap.ncbi.nlm.nih.gov/home/) to AnVIL.

Before you can do this, you must make sure that you have applied for and been granted permission to access the data. In some cases, this is a simple email request to the data managers, but in most cases, you will have to apply and be approved to use the data. For the latter pathway, there are two main steps for accessing controlled data through AnVIL:

1. Link your NIH account to your AnVIL (Terra) account. 

1. Bring data into your workspace.

This vignette covers step one. For information on finding data that have been deposited in AnVIL, we encourage you to check out the [Data](https://jhudatascience.org/AnVIL_Book_Getting_Started/data.html#data) chapter in the Getting Started on AnVIL guide. 

::: {.notice}
_Genetics_

**Novice**: no genetics skills needed

_Programming skills_

**Novice**: no programming skills needed
:::

::: {.notice}
**What will this cost?**
Linking your AnVIL ID to your NIH credentials does not cost anything. 

:::


## Link NIH Account to your AnVIL profile

When working with controlled-access data, it's very important that online platforms can verify your identity as a researcher.

We suggest using your institutional email to log in to AnVIL in most cases, **but it is required when working with controlled access data**.

> As part of new federal government security policies, Terra is required to integrate with the NIH Researcher Authentication Service (RAS) for identity proofing and enhanced security.  In order to link your NIH authorization to Terra, users of eRA Commons must transition to the use of Login.gov or ID.me credentials to access AnVIL controlled-access data in Terra. See [here](https://support.terra.bio/hc/en-us/articles/32634034451099-RAS-Integration-for-AnVIL-Data) for more details and instructions.

To link your NIH account to your AnVIL profile, go to [anvil.terra.bio/#profile](https://anvil.terra.bio/#profile). 

<img src="04-accessing_controlled_data_link_accounts_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_g3e6e33dc82b_0_0.png" alt="Open your AnVIL profile settings by clicking on the three line icon in the upper lefthand corner and then choosing Profile." width="100%" />

Next, look for the tab labeled "External Identities". Click "Log In To RAS" under the NIH Researcher Auth Service (RAS) section.

> Linking with RAS will allow Terra to automatically determine if you can access controlled datasets hosted in Terra based on your valid passport visas or your valid dbGaP applications via eRA Commons. Terra currently supports RAS authentication for AnVIL. Visit [AnVIL Portal](https://anvilproject.org/) to see what datasets are available.

<img src="04-accessing_controlled_data_link_accounts_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_g3e6e33dc82b_0_5.png" alt="Under the External Identities tab, choose the box that says 'Log in to RAS' under the NIH Researcher Auth Service (RAS) section." width="100%" />

This will take you to the NIH webpage in a new tab. Log in, and then navigate back to your AnVIL account. It may some time for your AnVIL credentials to be updated.

<img src="04-accessing_controlled_data_link_accounts_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_g3e6e33dc82b_0_9.png" alt="An NIH login page will open in a new tab." width="100%" />


::: {.notice}
You are required to renew the link between your RAS account and your AnVIL profile every 30 days to ensure continued access to controlled data.
:::


## Additional Resources

Information on how to request access to dbGaP can be found [here](https://grants.nih.gov/policy-and-compliance/policy-topics/sharing-policies/accessing-data/dbgap).

You can follow this step-by-step tutorial by the National Library of Medicine on how to apply for access to controlled access data through dbGaP [here](https://www.youtube.com/watch?v=-3tUBeKbP5c).

The National Library of Medicine has created a video on how to [assign downloaders for dbGaP data](https://www.youtube.com/watch?v=Yem3OH26kX4). This is especially helpful if you have a student working with data managed through dbGaP.

Read more about the NIH's Office of Data Science Strategy [Researcher Auth Service Initiative](https://datascience.nih.gov/researcher-auth-service-initiative). 
