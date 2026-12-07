# Dataverse AI Record Assistant

A model-driven Power Apps application for reviewing training course applications. A reviewer can check which requirements are outstanding, request an AI analysis and inspect the result alongside the application. The reviewer makes the decision.

[Download the unmanaged solution 1.0.0.0](DataverseAIRecordAssistant_1_0_0_0.zip) · [Power Apps maker portal](https://make.powerapps.com/)

The export includes the assembly and one registered **PostOperation** step (stage 40, asynchronous mode 1). The ZIP has SHA-256 `f68add4c177f46153a1b3beace9e4999925e0efea1f4f4901bdf3642b0314274`.

## How a review works

1. Open a **Training Course Application**. The record holds the course, qualifications, experience and reviewer comments.
2. Check the **Dataverse Readiness Panel**. The **Initialize Application Readiness Requirements** cloud flow creates checklist records. Each **Application Requirement** can track its section, status, blocking reason and next action.
3. Choose **Analyze with AI**. A JavaScript command calls the bound Dataverse custom API `lyr_QueueAnalysis` for the selected application.
4. The **Create** event on `lyr_aianalysis` triggers `DataverseAIRecordAssistant.Plugins.ProcessAnalysisPlugin` asynchronously. Review the linked **AI Analysis** record for status, summary, missing information, risk level, suggested decision, reasoning and recommended actions.

The analysis table also has fields for model, prompt version, confidence, processing time and errors. Restrict access to input snapshots and raw responses because they may contain applicant information.

## Development environment setup

Use a separate Dataverse development environment with permission to import unmanaged solutions, register plug-ins and configure Power Automate connections.

1. In **Power Apps → Solutions → Import solution**, select the unmodified ZIP. Check for Basic Solution (1.0), App Framework Infra Extensions (1.0.0.28) and App Module Assets (2.5), the managed dependencies reported at export. Map the Microsoft Dataverse connection reference to a connection in the target environment.
2. Check the model-driven app, the PCF control and the cloud flows. Review **Test Queue Analysis** before running it. Use a synthetic application from the target environment.
3. Verify that the asynchronous Create step for `lyr_aianalysis` is enabled. Configure its **Secure Configuration** privately in the target environment when restoring. Never put credentials in this repository or in unsecure configuration.
4. Test with a fictional application. Confirm the requirement rows appear, queue one analysis and follow its status. If processing stalls, inspect the asynchronous system job and the analysis error field before retrying.

The solution contains compiled components. Demo rows, credentials and the original plug-in source project are outside the package.
