



# From a Workspace {#downloading-workspace}

AnVIL workspaces have multiple ways for you to download your data. 

For this example, we are using a workspace that has fasta files saved in the workspace bucket. These fasta files contain bacterial sequences that include antibiotic resistance genes

::: {.notice}
_Genetics_

**Novice**: no genetics skills needed

_Programming skills_

**Beginner**: some comfort with the command line is necessary if you are choosing to download the data using this tool
:::

::: {.notice}
**What will this cost?**
Data egress (that is, moving data outside of a storage bucket) has costs associated with it. Most AnVIL Buckets are set as "Requester Pays", so you will incur the cost of moving the data. 

:::

## Downloading from the Files tab

In any AnVIL workspace, the Files tab can easily be reached by clicking on the folder icon on the right-hand side of the page.

<img src="05-downloading_data_workspace_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_h72b2dbcf88b75f65_0_0.png" alt="You can find the Files tab in any AnVIL workspace by clicking on the folder icon on the right-hand menu." width="100%" />

In the Files tab, you will see the data associated with the workspace. For this particular workspace, three .fna files are saved in the top-level directory. Clicking on the name of a file allows you to see additional details.

<img src="05-downloading_data_workspace_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_h72b2dbcf88b75f65_0_30.png" alt="Clicking on the name of the data file allows you to see additional details about the file." width="100%" />

The file details are displayed as a pop-up. You can click the "Download For .." button to directly download the file onto your computer. This button will have an estimated egress cost for downloading the file. In the example shown, downloading the file will cost less than $0.01 and is automatically charged to the billing project associated with the workspace.

<img src="05-downloading_data_workspace_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_h72b2dbcf88b75f65_0_37.png" alt="From the File Details popup, you can click the Download button to download the file onto your desktop. This button will have an estimated egress cost for downloading the file." width="100%" />

If you are comfortable with the command line, you can also find the code to download each file using a terminal in the file details pop-up. Note that downloading it this way will still have an associated egress fee.

<img src="05-downloading_data_workspace_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_h759876f7829f737b_0_1.png" alt="The commands for downloading the file using a terminal window can also be found in the pop-up." width="100%" />

## Downloading from the Google bucket

We can also download files from the Google bucket where the data is stored. This can be accessed in two ways: first, from the Files tab; and second, from the file details popup.

Click on the folder icon on the right-hand side of the page to access the Files tab.

<img src="05-downloading_data_workspace_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_h72b2dbcf88b75f65_0_0.png" alt="You can find the Files tab in any AnVIL workspace by clicking on the folder icon on the right-hand menu." width="100%" />

On the left side of the page, there is a link that says “Open bucket in browser” that will take you to the Google bucket associated with this workspace. 

<img src="05-downloading_data_workspace_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_h72b2dbcf88b75f65_0_10.png" alt="On the left side of the page, there is a link that says “Open bucket in browser” that will take you to the Google bucket associated with this workspace." width="100%" />

The Google bucket opens in a new tab. Each file saved within this bucket will be listed in a table. From the table, you can download the individual files by clicking the download icon on each row. Note that downloading it this way will still have an associated egress fee.

<img src="05-downloading_data_workspace_files/figure-html//1lSUfsg_oja-Iqq5pTFD1VOuR32GLUq2l-sCBYNO3OTg_h72b2dbcf88b75f65_0_19.png" alt="The Google bucket opens in a new tab. Each sample can be downloaded by clicking the download icon associated with it." width="100%" />


