## Step 1. Set up Terra and Google Cloud.

1. Clone (download) [this repository](https://github.com/GargGroup/BioDivGenomics) on your local: `git clone https://github.com/GargGroup/BioDivGenomics.git`.
2. Create your Terra account on Terra if you don't have it: Go to the [Terra App top page](https://app.terra.bio/), click the left top three lines icon button, and click the "Login" button, and then a login page pops up, log in with your Gmail (Google ID).
3. Create your Google Cloud account if you don't have it: Go to the [Google Cloud page](https://console.cloud.google.com/welcome).
4. Log in to Terra, then set up your "billing project" on Terra, that is to connect your Google Cloud account and your "workspace" on Terra.

## Step 2. Import our workflow on Dockstore to your Terra account's workflows.

1. Click the "Launch with Terra" button" on the right sidebar on [our workflow page at Dockstore](https://dockstore.org/workflows/github.com/GargGroup/BioDivGenomics/bio-diversity-genomics-garg:main), and you are moved to the "Import Workflow" page. On the page, select your "Destination Workflow", and click the "IMPORT" button. Then you see your imported workflow under the "WORKFLOWS" menu.

## Step 3. Upload your test data.

1. Click the "DATA" menu. Click the "OTHER DATA" - "Files" link, and click the "UPLOAD" button. Upload the 3 files: `test.hifi.fastq`, `test.hic.R1.fastq`, `test.hic.R2.fastq` at the [input directory](https://github.com/GargGroup/BioDivGenomics/tree/main/input).
2. Click the uploaded 3 file one by one, you see the Terminal download command: such as "gsutil cp gs://fc-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXX/test.hifi.fastq .". Then note the 3 URLs. These are your Google Storage URLs. Terra is using Google Cloud.
    ```
    gs://fc-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXX/test.hifi.fastq
    gs://fc-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXX/test.hic.R1.fastq
    gs://fc-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXX/test.hic.R2.fastq
    ```
3. Check our test data [.tsv file](https://github.com/GargGroup/BioDivGenomics/blob/main/terra/data/sample.tsv). Open the file on your Excel or other software, then replace the URLs with your own URLs you got above.
4. Upload the created .tsv file at DATA - IMPORT DATA - Upload TSV.

## Step 4. Run the workflow with your test data.

1. Go to the "WORKFLOWS" menu. Select their imported workflow's link.
2. Select "Run workflow(s) with inputs defined by data table".
3. Select Step 1: Select the root entity type (it is "sample" if you don't change the entity).
4. Select Step 2: Click the "SELECT DATA" button, and check the checkbox you want to run. Any data line works with the workflow.
5. Click the "INPUTS" button on the bottom area, and click the "Use Default" link if you see it. The "Attribute" is to bind the table type test data's column and the input variable. For the "is_test" variable's "Attribute", keep empty for now.
6. Click the "OUTPUTS" button on the bottom area, and click the "Use Default" link. It is to bind the output variables with the test data column.
7. Click the "RUN ANALYSIS" button. Enter a comment, and click the "LAUNCH" button. Then a job starts.
8. Go to "JOB HISTORY". Our workflow's job takes 4 minutes with our test data.
7. After finishing the job, you can lick the "Submission" link  (click for details) to go to the details page.
9. You see 3 icon links on the links column. The important one is 3 lines icon ("Job Manager"). If you have an error, you see the error message there.
10. If the job succeeded, go to the "DATA" - "TABLES" - "sample" link. See the data line you used, you see the new columns are added, and the file name and link to download. Click the file name link, and click the "DOWNLOAD FOR ..." button to download the file. Note when you download the `*.tar.gz` file, we confirmed the file name is renamed to the `*.tar.tar`. In this case, you can rename the `*.tar.tar` to the `*.tar.gz` again. and can use it with the `tar` command.

**If you have questions, you can email Terra support: `support@terra.bio`.**







