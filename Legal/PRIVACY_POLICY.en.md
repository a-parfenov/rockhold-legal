# {{ site.data.legal.app_name }} Privacy and Personal Data Processing Policy

Edition: 1.4

Revision date: December 27, 2026

Policy publication page: https://a-parfenov.github.io/rockhold-legal/privacy/

Support: support@rockhold.ru.

Personal-data enquiries: privacy@rockhold.ru.

## 1. Scope

This Policy describes personal data processing when {{ site.data.legal.app_name }} (the "App"), an account, and synchronization are used, when support is contacted, and when the legal-document website is visited. The Operator's details are set out in section 10.

The Policy covers data whose processing is determined by the Operator. Independent processing by the operating system, app stores, and external services is also governed by those parties' documents.

The addenda in sections 11 and 12 form part of this Policy. Each applies to the extent that the relevant law governs the particular processing. The app language, currency, and device region settings do not by themselves determine which addenda apply. Mandatory rights under other applicable laws remain available.

User Agreement: https://a-parfenov.github.io/rockhold-legal/terms/. Separate consent to personal data processing: https://a-parfenov.github.io/rockhold-legal/consent/.

## 2. Usage Scenarios

Without an account, the financial database remains on the device and is not sent to the Operator. System backups and transfers of files to services selected by the User depend on the User's actions and device settings.

With consent for online features, the App makes technical requests to obtain rates and check server availability. Without this consent, ordinary network requests do not start; local use remains available. Connections involve processing the network address and technical information about the request, the App, and the operating system.

When an account is used, the Operator receives registration, sign-in, and supported server-synchronization data.

Support enquiries involve processing the sender's address, message content, and materials supplied by the User. Users should not send passwords, verification codes, or their full financial database if less information is sufficient to resolve the issue.

The legal-document website is hosted on GitHub Pages. When the website is visited, GitHub records the visitor's IP address for security purposes under its privacy policy. The financial database and RockHold account details are not sent to that website.

## 3. Data Categories

The following data is processed in the relevant scenarios:

- **Account and access data:** email addresses, verification status, account identifier, registration country, sign-in method, registration and sign-in dates, and session and device information. The password entered is processed during registration and sign-in; a cryptographic hash is stored for subsequent verification.
- **Sign-in method data:** the provider's user identifier and information authorized for transfer, including name and email address. Technical data for previously linked sign-in methods may be processed to maintain the link and terminate access.
- **Optional profile details:** the name, date of birth, and image provided by the User.
- **Financial data:** information supported by synchronization about accounts, balances, transactions, transfers, categories, budgets, currencies, goals, reserves, money allocation, planned and recurring entries, credit obligations, and repayments, including names and notes.
- **Settings and technical information:** App settings, installation and device identifiers, App and record versions, connection information, and request results.
- diagnostic information about App operation and synchronization: Account, device, data-set and generation identifiers; App and build versions; time and outcome; limited reason and stage codes; counts of pending and completed actions, queue states, and technical synchronization checkpoints; when notifications are used, the Apple Push Notification service (APNs) delivery token;
- **Document-acceptance records:** document-edition and text identifiers, selected permissions and refusals, decision and server-recording times, decision ID and a pseudonymous receipt; for a live account, a link to that account.
- **Enquiries:** the sender's contact details, correspondence, and materials provided.

The Operator does not receive Face ID or Touch ID biometric templates. The App does not request access to contacts, location, or the advertising identifier to provide the features described.

Financial information may contain personal data of the User and other people. The absence of a name or email address in an individual record does not itself make that record anonymous.

The local-notification journal, backup and export files, App-lock settings, and system permissions are not sent to the server. Session tokens are sent to the server to authenticate and authorize requests, but are not included in diagnostic events. If a diagnostic retry is deferred because the App is locked, a limited code for that reason is sent; the lock password and biometric data are not sent.

For diagnostics, the App uses delayed information provided by iOS through MetricKit: counts of crash and hang reports and the total duration of hangs. Their delivery and completeness depend on iOS. Only those counts and duration are sent to the server, not the original reports, stack traces, dumps, names of financial records, amounts, notes, request or response bodies, or access tokens. No third-party analytics or crash-reporting SDK is used for this purpose.

## 4. Purposes and Legal Grounds

- **Registration, sign-in, and access recovery.** Account and sign-in method data and necessary technical information are used. The ground is entering into and performing the User Agreement.
- **Synchronization, restoration, and deletion of data.** Financial data transmitted, settings, and technical information are used. The ground is performance of the User Agreement.
- **Displaying an optional profile.** The name, date of birth, and image provided are used. The ground is consent.
- **Service protection and troubleshooting.** Necessary account, connection, and technical-event data are used. Grounds are performance of the User Agreement, data-protection duties, and the Operator's legitimate interests, subject to the User's rights.
- **Evidence of document acceptance.** Editions, times, and associated identifiers are used. Grounds are performance of the User Agreement and the duty to demonstrate the grounds for processing.
- **Handling enquiries.** Contact details, the message, and necessary materials are used. Grounds are performance of the User Agreement, legal duties, and the legitimate interest in responding to an enquiry.

Where the law requires consent to entrust processing or to carry out another separate operation, that consent is obtained separately.

The Operator does not sell personal or financial data or use it for advertising or tracking across apps and websites.

Calculations and forecasts are intended for personal use. The Operator does not use them to make solely automated decisions producing legal effects for the User.

Processing includes collection, recording, systematization, accumulation, storage, clarification, retrieval, use, disclosure where provided for, blocking, deletion, and destruction. Information systems are used for processing; the Operator may review enquiries personally.

## 5. Storage and Recipients

RockHold uses a primary database and backups for its server features. Collection and storage are subject to localization requirements where the law imposes them.

The service uses:

- **Yandex LLC (ООО «Яндекс»), Yandex ID:** sign-in selected by the User and exchange of authorized profile details. The provider processes the User's account data for this service independently under its own terms.
- **Apple, Sign in with Apple:** sign-in when selected by the User and exchange of information needed to sign in.
- **Yandex LLC (ООО «Яндекс»), mail service:** receipt and storage of enquiries sent to the support and privacy addresses.
- **Yandex.Cloud LLC (ООО «Яндекс.Облако»), Yandex Cloud Postbox:** sending service emails, involving the recipient address, message content, and delivery information.
- **Cloudflare, Inc.:** delivery and protection of server connections, domain name services, and email forwarding, involving the transmitted content of requests and messages, including sign-in and synchronization data, and technical connection information.
- **GitHub:** hosting the public legal-document website on GitHub Pages and recording visitor IP addresses for security purposes under GitHub's policy.
- **Apple, APNs:** notification delivery; Apple receives the device token and a general technical signal without the email address, account identifier or financial data, and processes technical connection information.

Entrusting processing to technical contractors is arranged in accordance with applicable legal requirements and the terms of the services used.

Cloudflare, Inc. is registered in the USA and uses distributed infrastructure in various countries. When a connection is proxied, it is decrypted at a Cloudflare node and sent to the RockHold server over a secure connection. The Operator has not configured geographic processing restrictions in Cloudflare. Cloudflare's processing of connections, technical information, and forwarded email is not limited to the country where RockHold's primary database is located.

When external services are used, data may be processed in other countries. The rules and ways to protect your rights may differ there. Transfers are subject to the requirements of applicable law. Section 12 sets out additional requirements for cross-border transfers.

Apple processes data associated with the App Store and TestFlight under its own documents. System backups in iOS and iCloud, and services to which the User independently sends files, are governed by their terms. When servicing a previously linked sign-in method, the Operator may exchange necessary technical information with the relevant provider, including a request to terminate access.

The server obtains rates from external reference data sources. The User's financial records are not sent to those sources.

## 6. Deletion and Retention

After the server successfully executes an account-deletion request, active sessions end and account and profile details and links to sign-in methods and devices are deleted. Associated financial data and settings are deleted from the live server database within seven days. The account cannot be restored.

Deleting financial data retains the account. Previous server-side financial data is no longer used for synchronization or restoration and is deleted within seven days.

Local safety backups and previously exported files exist separately. Consequences for data on the device are shown before the action is confirmed. The User independently deletes copies they have sent to other people or services.

The following retention periods apply:

- active account and synchronization data: while the relevant features are used;
- optional profile details: until removed, the relevant consent is withdrawn, or the account is deleted;
- minimal evidence of document acceptance and consent choices: while the decision is active and for three years after replacement, withdrawal or account deletion; the current choice is also retained to enforce processing restrictions;
- technical deletion receipts: no more than 30 days;
- Detailed diagnostic events — 7 days; incident information and diagnostic-command results — 30 days. Automatic deletion starts after those periods. Under heavy load, physical deletion may take additional time. A technical sequence marker used to prevent old events from being accepted again is retained until the device or Account is deleted. The APNs token is retained while linked to the device and is deleted when the device or Account is deleted or the token is found invalid.
- RockHold technical logs: no more than 90 days;
- server backups: no more than 35 days from creation;
- support correspondence: no more than three years after the last message, unless the circumstances of the enquiry require earlier deletion.

Backups are used for disaster recovery. Confirmed deletions are taken into account during recovery. The backup retention cycle does not override mandatory personal-data destruction deadlines.

When a ground for processing ceases to apply, the Operator stops that processing and destroys the data within the applicable period. If timely destruction is impossible, blocking and subsequent destruction as provided by law apply. Retaining data to fulfil a separate legal duty is permitted only to the extent necessary.

Evidence is used to enforce processing restrictions and protect legitimate interests in disputes about consent. After account deletion, the journal is unlinked from the account; the receipt pseudonym, editions, decision scope and dates remain. The journal contains no name, email, financial records, password or tokens. The receipt ID is available in settings and may be saved for a later enquiry. This limited evidence journal is not a recoverable account copy.

## 7. Data Security

Secure connections, access controls, and organizational and technical measures are used to protect against unauthorized access, alteration, disclosure, and destruction.

Passwords, verification codes, tokens, and financial-record content must not be included in RockHold technical logs. The Operator responds to incidents and notifies competent authorities in the cases and within the periods required by law.

No system provides absolute security. The User should protect their device, email, and access credentials.

Backup and export files may contain financial and profile details. Protection of a `.rockholdbackup` file is not encryption using the User's individual password. Exported files should be made available only to trusted recipients.

## 8. Rights and Enquiries

The User may obtain information about processing, request clarification, blocking, or destruction of data where provided by law, withdraw consent, and challenge the Operator's actions before the competent data-protection authority or a court.

Requests are sent to privacy@rockhold.ru. Information about the Operator required by law is available on request at this address. To protect data, the Operator may request information needed to verify the requester and their authority. Passwords and sign-in codes are not required for this purpose.

Requests are handled within the periods set by applicable law for the relevant right. Sections 11 and 12 describe additional rights and procedures.

Withdrawal of consent for optional profile details does not automatically delete the account. If consent is withdrawn for processing without which a selected server feature cannot lawfully be provided, that feature may become unavailable.

Processing on a separate contractual or legal ground may continue to the extent necessary. The User may separately request account deletion and termination of the corresponding relationship.

## 9. Minors, Mandatory Rights, and Updates

The App is intended for Users aged 14 and above. Where consent or another action must be given or taken by a legal representative, the Operator must verify the representative's authority. A minor's own checkmark does not replace the representative's consent.

For Users in Belarus, additional rights and procedures are taken into account where Belarusian law applies. Consent to process the personal data of a person under 16 is given by a legal representative, except where the law provides otherwise.

The User's mandatory rights under the applicable law of their country are preserved.

Where a legal representative is required, they contact privacy@rockhold.ru before the relevant server features are used. The Operator proportionately verifies authority and records the consent scope, document edition and date; passport details are not automatically collected from all users.

If language editions differ, the Russian text prevails, subject to the user's mandatory rights.

When data categories, purposes, recipients, or other material conditions change, the Operator updates the Policy and takes the necessary steps to inform Users and obtain consent. Merely publishing a new Policy does not replace consent where it is required by law.

## 10. Operator Details

The personal-data operator for RockHold is Anton Sergeevich Parfenov (Парфенов Антон Сергеевич), acting as an individual.

Personal data processing and account deletion: privacy@rockhold.ru.

App support: support@rockhold.ru.


## 11. United States Addendum

### 11.1. Scope and information we process

This addendum applies to the extent that United States federal or state law governs our processing of your personal information. Sections 2–6 describe what we collect, where it comes from, why we use it, who receives it, and how long we keep it.

We obtain information from you when you use the App or contact support, from your device, and from the sign-in provider you choose. When you visit the legal-document website, GitHub receives the technical information described in section 2. The main categories include identifiers and contact information, account and access information, financial records transmitted for synchronization, optional profile details, device and service activity information, records of document acceptance, and support communications. Section 2 explains when financial records stay on your device.

We use this information to operate accounts, synchronize data, protect the service, respond to enquiries, and carry out the other purposes in section 4. Section 5 explains who receives information and why. We do not sell personal information or use it for targeted advertising or tracking activity across apps and websites.

### 11.2. Your rights and how to submit a request

Depending on state law, you may have the right to confirm whether we process your information, access it or receive a portable copy, correct or delete it, and learn about recipients. Where applicable, you may opt out of the sale of your personal information, its sharing for cross-context behavioral advertising, and its processing for targeted advertising or for profiling used to make decisions with legal or similarly significant effects. Some laws also let you limit certain uses or disclosures of sensitive information.

Send your request to the privacy contact in section 10 and identify the right you want to exercise. Where the law allows, an authorized agent may submit it on your behalf. We take proportionate steps to verify identity and authority only as permitted or required for the particular request. We do not ask for passwords or sign-in codes for this purpose. We respond within the time required for the request.

If applicable law gives you an appeal right and we deny your request, our response will explain why and how to appeal. You may appeal using the same privacy contact and referencing your original request. If an appeal is denied, we will tell you how to contact the competent authority where required. We do not treat you differently for exercising your rights in a manner prohibited by law.

### 11.3. Additional information for California

Where the California Consumer Privacy Act (CCPA) applies, California residents may request the categories and specific pieces of personal information collected, sources, purposes, and categories of recipients. They may also request correction or deletion, subject to statutory exceptions.

Under the current practices in sections 2–6, categories may include identifiers, contact and account information, commercial information from synchronized financial records, internet activity and technical interactions, optional profile characteristics such as age if date of birth is provided, and support communication content. Sections 4–6 describe recipients, purposes, and retention.

The rights to opt out of sale or sharing for cross-context behavioral advertising and to limit the use of sensitive information apply where the law provides them.

RockHold does not use its own cross-site tracking tools in the App or on the legal-document website. A browser's Do Not Track signal does not change the processing by RockHold described in this Policy. Sections 2 and 5 explain the technical information received by external services.

### 11.4. Children

The App is intended for people aged 14 or older. If you are a parent or legal guardian and believe a child under 13 provided us with personal information, contact us using section 10. We will review the request and take the steps required by applicable law.

## 12. Additional Requirements for Personal Data Processing

### 12.1. Scope, purposes, and consent

This addendum applies to the extent that Federal Law No. 152-FZ of July 27, 2006, on Personal Data governs the processing. Section 10 provides the Operator's details and contact information. Sections 2–6 describe the data categories, purposes, grounds, recipients, and retention periods.

The Operator relies on the grounds described in section 4. Depending on the purpose, these may include entering into or performing the User Agreement, fulfilling a legal duty, consent, or another ground permitted by law. If consent is required for a particular processing activity, it is obtained separately from other information and documents the User confirms or signs. Consent for optional profile details can be withdrawn separately from account use. If the law requires a legal representative to act, the procedure in section 9 applies.

### 12.2. Data subject rights and deadlines

You or your representative may request information about processing and access to your personal data under Article 14. Where the law provides, you may request correction, blocking, cessation of processing, or destruction of data and withdraw consent. You may challenge the Operator's actions or omissions before the competent data protection authority or a court.

Send the request using the contact in section 10. If Article 14(3) applies, provide the number, date of issue, and issuing authority of the requester's main identity document, and information showing the relationship with the Operator or confirming the processing. Sign the request. An electronic request uses an electronic signature as prescribed by law. Passwords, sign-in codes, and your full financial database are not needed for the request.

The Operator provides information about processing and access to the data at the time of the enquiry or within 10 working days of receiving the request. If the Operator refuses, it sends a written reply explaining the reasons and legal basis within 10 working days of the enquiry or receipt of the request. The applicable period may be extended by up to five working days with a reasoned notice. Articles 20 and 21 set separate deadlines for correction, blocking, cessation of processing, and destruction. After you withdraw consent, processing may continue only to the extent supported by a separate lawful ground.

### 12.3. Localization and cross-border transfers

When personal data of citizens of the Russian Federation is collected, including online, the law requires that recording, systematization, accumulation, storage, correction, and retrieval use only databases in Russia, subject to statutory exceptions.

Article 12 requires obtaining the prescribed information about recipients before filing a cross-border transfer notice. The transfer notice is filed with the competent data protection authority before the transfer begins and separately from the Article 22 processing notice. Transfers to destinations outside that authority's current list, including the United States, are subject to statutory conditions and waiting periods, taking into account exceptions and the authority's decisions.

Section 5 describes processing by Cloudflare's distributed infrastructure. Collection, storage, and cross-border transfer requirements apply to the respective activities. You may use the contact in section 10 to request information about processing and recipients that the Operator is required to provide.
