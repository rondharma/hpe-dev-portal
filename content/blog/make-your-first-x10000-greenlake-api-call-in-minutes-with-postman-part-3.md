---
title: Make your first X10000 GreenLake API Call in minutes with Postman Part 3
date: 2026-12-28T09:19:00.000Z
author: Ron Dharma
authorimage: /img/rondbust.jpg
thumbnailimage: /img/x10000-functions.png
disable: false
tags:
  - hpe-greenlake-api
  - hpe-alletra-x10000
---
<style>
/* Base article font */
body {
    font-family: Arial, Helvetica, sans-serif;
    font-size: 18px;
    line-height: 1.6;
    color: #333333;
}

table {
    display: block;
    width: max-content !important;
    max-width: 100%;
    overflow: auto;
     -webkit-box-shadow: none;
    -moz-box-shadow: none;
    box-shadow: none;
    border:1px solid grey;
}

td {
   -webkit-box-shadow: none;
    -moz-box-shadow: none;
    box-shadow: none;
    border:1px solid grey;
    text-align: left !important;
     font-weight: normal !important;
    padding: 10px !important;
}

/* Format table headers */
th,
thead tr:first-child td {
  -webkit-box-shadow: none;
  -moz-box-shadow: none;
  box-shadow: none;
  border:1px solid grey;
  text-align: center !important;
  padding: 10px !important;
  font-weight: bold !important;
}

/* All list item */
li {
   font-size: 20px !important;
   line-height: 1.4;
   max-width: none;
}

/* Make numbered list font of 18 pt */
ol li{
 font-size:20px !important;
}

/* Make bulleted list font of 18 pt */
ul li{
 font-size:20px !important;
}

/* Make hyperlinks match surrounding text */
a {
    font-size: inherit;
    line-height: inherit;
}

figure {
    display: block;
    text-align: center;
    margin: 18px auto;
}

figure img {
    max-width: 100%;
    height: auto;
}

figcaption {
    display: block;
    font-size: 18px;
    font-style: italic;
    text-align: left;
    margin-top: 1px;
}
</style>

## Part 3: REST API calls for HPE Alletra Storage MP X10000 File Storage

This third article builds on the authentication and API discovery workflow introduced in [Part 1](https://developer.hpe.com/blog/make-your-first-x10000-api-call-in-minutes-with-postman-and-hpe-greenlake-part-1/) and the object storage management examples in [Part 2](https://developer.hpe.com/blog/make-your-x10000-api-call-in-minutes-part-2/).

In Part 3, we'll explore how to manage NFS file shares on HPE Alletra Storage MP X10000 using HPE GreenLake File Storage REST APIs.

As in the previous articles, we'll use Postman to execute and validate REST API requests without writing automation code.

### Introduction

In the first two articles of this series, we explored how HPE GreenLake REST APIs simplify the management of HPE Alletra Storage MP X10000:

* [Part 1](https://developer.hpe.com/blog/make-your-first-x10000-api-call-in-minutes-with-postman-and-hpe-greenlake-part-1/): Authentication and Your First API Calls demonstrated how to configure Postman, authenticate with HPE GreenLake, and execute REST API requests.
* [Part 2](https://deploy-preview-3453--hpe-dev-portal.netlify.app/blog/make-your-x10000-api-call-in-minutes-part-2/): Object Storage Management focused on creating S3 buckets, configuring access policies, creating IAM users, and monitoring asynchronous operations.

In this third article, we'll focus on managing file storage resources through the HPE GreenLake File Storage REST API. 

At the time of writing, X10000 supports NFSv4.1 for file storage access. For more information about supported protocols and capabilities, refer to the [HPE support website](https://support.hpe.com/km/document/sd00003450en_us/page/GUID-1C7C1664-808D-4F3C-B681-70A31D583589.html).

File storage provisioning is an important part of deploying enterprise applications, particularly when multiple client servers require shared access to data. Automating these operations helps administrators and managed service providers provision and manage file storage consistently across X10000 systems. 

Automating these operations allows administrators and Managed Service Providers (MSPs) to provision file storage consistently across their X10000 systems.

Using Postman, I'll demonstrate how to:
1. Import the File Storage REST API specification into an existing Postman collection.
2. Create an NFS file share with configurable client access and capacity limits.
3. Monitor asynchronous operations to verify successful provisioning.
4. Discover existing file shares and retrieve their unique identifiers.
5. Delete file shares that are no longer required.
6. Retrieve historical file system capacity metrics.

These examples provide a practical foundation for automating X10000 file storage provisioning and management.

### Deploying the File Storage REST API in Postman

I'll reuse the Postman environment and authentication configuration established in [Part 1](https://developer.hpe.com/blog/make-your-first-x10000-api-call-in-minutes-with-postman-and-hpe-greenlake-part-1/).

#### Step 1: Download the File Storage REST API Specification

1. Navigate to the HPE GreenLake [File Storage REST API documentation](https://developer.greenlake.hpe.com/docs/greenlake/services/file-storage/public/openapi/file-storage-public-v1alpha1/file-storage-api).
2. Download the OpenAPI specification in JSON format.
3. Save the JSON file locally.

The OpenAPI specification describes the available REST API operations, including their endpoints, request parameters, and response structures.

#### Step 2: Import the API Specification into Postman

1. Open Postman.
2. Select Import in the Collections workspace.
3. Select the downloaded File Storage API JSON file.
4. Complete the import.

Postman creates a collection containing the available REST API operations, organized into folders.

#### Step 3: Move the File Storage API Folder into the Existing Collection

To reuse the authentication configuration from Part 1:

1. Locate the newly imported File Storage API collection in the Collections panel.
2. Expand the collection to display its folders.
3. Left-click and drag the **file-storage** folder into the existing **HPE GreenLake API for Data Services**. This collection was configured in Part 1.
4. Verify that the imported requests inherit the OAuth 2.0 authentication settings from the parent collection.

This allows you to execute File Storage REST API requests using the authentication configuration established earlier.

![move file storage up](/img/move-and-drop-file-storage-under-current-collections.png "Figure 1. Import the file storage REST API json to the current Collections")

**Figure 1.** Moving the imported file storage REST API folder into the existing **HPE REST API for Data Services collection**.

Required permissions for file storage API is documented in developer.greenlake.hpe.com:
[https://developer.greenlake.hpe.com/docs/greenlake/services/file-storage/public#required-permissions.](https://developer.greenlake.hpe.com/docs/greenlake/services/file-storage/public#required-permissions)

### CASE 1: Create an NFS File Share

Creating an NFS file share is a common storage administration task when applications or servers require shared access to data.

The HPE GreenLake File Storage REST API provides a `POST` operation for creating file shares.

**Method:** `POST`

**Request URL:** `{{baseUrl}}/file-storage/v1alpha1/devtype7-storage-systems/:systemId/file-shares`

#### Configure the Request Body

For this example, we'll create a file share named dfs-share-rrd with a 300 GiB hard capacity limit and a 200 GiB soft capacity limit.

Use the following JSON request body:

```json
{
  "accessClients": [
    {
      "clients": "*"
    }
  ],
  "filesystemName": "dfs-share-rrd",
  "hardLimitInBytes": 322122547200,
  "softLimitInBytes": 214748364800
}
```

#### Request Parameters

| **Parameter**      | **Value**       | **Description**                |
| ------------------ | --------------- | ------------------------------ |
| `accessClients`    | `*`             | Allows access from all clients |
| `filesystemName`   | `dfs-share-rrd` | Filesystem name                |
| `hardLimitInBytes` | `300 GiB`       | Maximum storage capacity       |
| `softLimitInBytes` | `200 GiB`       | Soft capacity limit            |

**Note:** 

* The wildcard * allows unrestricted client access. For production environments, consider restricting access to specific IP addresses or hostnames.
* The published API schema requires `filesystemName` and supports an `accessClients` array for specifying a number of clients that can access the share.
* The client access configuration accepts IP addresses, hostnames, and supported wildcard patterns.

For this example, I'll create a new file-share with name: `dfs-share-rrd`

#### Execute the Request in Postman

1. Select the POST operation for creating a file share.
2. Enter the required systemId identifying the target X10000 system.
3. Open the Body tab.
4. Select raw and choose JSON as the content type.
5. Enter the JSON request body shown above.
6. Click Send to submit the request.

As shown in Figure 2, the API returns a response indicating that the file share creation request has been accepted.

![Create NFS](/img/post-body-to-create-a-file-share.png "Creating an NFS file share using POST REST API")

**Figure 2.** Creating an NFS file share using the POST REST API.

#### Verify File Share Creation

File share creation is an asynchronous operation. The API accepts the request and processes it in the background.
 
To verify that the operation completes successfully, we'll reuse the task monitoring REST API introduced in Part 2.

**Method:** `GET`

**Request URL:** `{{oldUrl}}/api/v1/tasks/:id`

Follow these steps:

1. Execute the file share creation request.
2. Retrieve the task URI from the response's Location header.
3. Use the task monitoring REST API to check the operation's progress.
4. Continue checking until the task reaches a completed state.
5. Verify that the task completed successfully before proceeding.

Figure 3 shows the task monitoring response after the file share creation operation completes.

![Status check for NFS creation](/img/get-task-api-for-post-create-nfs-share-status.png "Task to validate completion of NFS creation")

**Figure 3.** Monitoring the asynchronous file share creation task.

### CASE 2: Discover the Newly Created File Share

After creating the file share, the next step is to retrieve its unique **File Share ID**.

This identifier is required for subsequent REST API operations, such as retrieving file share details or deleting the share.

The following GET operation retrieves information about file shares associated with a specific X10000 system.

**Method:** `GET`

**Request URL:** `{{baseUrl}}/file-storage/v1alpha1/devtype7-storage-systems/:systemId/file-shares`

#### Configure the Request in Postman

In the Collections panel, navigate to: **file-storage → v1alpha1 → devtype7-storage-systems → {systemId} → file-shares.**

Select the `GET` operation and configure the required parameters.

| **Parameter**        | **Example value**                                                  | **Description**                                          |
| -------------------- | ------------------------------------------------------------------ | -------------------------------------------------------- |
| `systemId`           | `X10000 Serial Number`                                             | Identifies the storage system                            |
| `select`             | `id,path,state,ipRestricted,protocol,endPoint,SystemId,fileSystem` | Specifies the fields returned in the response                            |
| `filter`             | `filesystem.name eq dfs-rrd-share`        | Filters the results by file system name                                        |
| `sort`               | `path asc`                                | Sorts the results by share path in ascending order                           |

Note: The filter uses **dfs-share-rrd**, matching the file system name specified in Case 1.

#### Retrieve the File Share ID

1. Enter the target `X10000 systemId`.
2. Configure the `select` parameter to return the required fields.
3. Apply the `filter` parameter to locate the newly created file share.
4. Click `Send` to execute the request.
5. Locate the `id` field in the JSON response.

The response provides information about the file share, including:

* Unique File Share ID
* NFS share path
* Access protocol
* Share state
* Associated filesystem
* Client access configuration

The API also supports [filtering, sorting, and pagination](https://developer.greenlake.hpe.com/docs/greenlake/services/file-storage/public/openapi/file-storage-public-v1alpha1/file-storage-api/file-shares/devicetype7fileshareslistbysystemid) to simplify file share discovery.

As shown in Figure 4, the newly created file share's unique identifier is highlighted in the JSON response.

**Record this File Share ID**, as it will be used in Case 3.

![Discovering File Shares](/img/get-to-discover-file-id-of-newly-created-fileshare.png "Figure 4. X10000 File share discovery")

**Figure 4.** Discovering existing X10000 file shares using the GET REST API.

### CASE 3: Delete an Existing File Share

When a file share is no longer required, you can remove it using the DELETE REST API operation `DELETE` REST API operation. 

When a file share is no longer required, you can remove it using the DELETE REST API operation.

For this example, we'll use the **File Share ID** retrieved in Case 2.

**Method:** `DELETE`

**Request URL:** `{{baseUrl}}/file-storage/v1alpha1/devtype7-storage-systems/:systemId/file-shares/:fileShareId`

#### Execute the DELETE Operation

In Postman, navigate to: **file-storage -> v1alpha1 -> devtype7-storage-systems -> {systemId} -> file-shares -> {filesShareId}**

Follow these steps:

1. Select the `DELETE` operation.
2. Enter the target X10000 `systemId`.
3. Enter the `fileShareId` retrieved in Case 2.
4. Verify that the selected file share is the intended deletion target.
5. Confirm that the file share is no longer in use and meets the API's deletion requirements.
6. Click `Send` to submit the deletion request.

**Important:** The `DELETE` operation may also remove the underlying file system when the `delete-filesystem` parameter is enabled. Review this setting carefully before submitting the request.

#### Verify File Share Deletion

File share deletion is an asynchronous operation.

To verify completion:

1. Retrieve the task identifier returned by the `DELETE` operation.
2. Use the `GET` Tasks REST API introduced earlier to monitor the operation.
3. Confirm that the task completed successfully.
4. Execute the `GET File Shares` operation from Case 2.
5. Verify that the deleted file share no longer appears in the returned list.

Figure 5 demonstrates the DELETE operation in Postman.

![Discovering File Shares](/img/post-delete-of-the-existing-filesystemid.png " X10000 File share discovery")

**Figure 5.** Deleting an X10000 file share using the DELETE REST API.

### Case 4: Retrieve Historical File System Capacity Metrics

In addition to managing file shares, the HPE GreenLake REST APIs provide access to historical file system capacity information.

These metrics help administrators understand storage consumption and monitor capacity utilization over time.

To retrieve capacity history, you must first identify the **File System ID** associated with the file share.

#### Understanding File Shares and File Systems

Although file shares and file systems are closely related, they serve different purposes.

* **File System:** Organizes and manages files, directories, and their underlying storage resources.
* **File Share:** Provides network access to files and directories, typically through protocols such as NFS or SMB.

For X10000, the file share provides NFS access to the associated file system.

The REST APIs use different identifiers to manage these resources.

| **Identifier**           |  **Purpose**                                      |
| ------------------------ | ------------------------------------------------- |
| File Share ID            | Identifies a file share for management operations |
| File System ID           | Identifies the underlying file system             |
| System ID                | Identifies the X10000 storage system              |

#### Step 1: Retrieve the File System ID

Use the `GET File Shares` REST API operation demonstrated in Case 2.

The response includes information about the file share and its associated file system.

In Postman:

1. Select the `GET` File Shares operation.
2. Enter the target `systemId`.
3. Apply a filter to locate the required file share.
4. Click `Send`.
5. Locate the associated file system information in the JSON response.
6. Record the `File System ID`.

Figure 6 highlights the File System ID associated with the selected file share.

![](/img/get-file-system-id-using-the-name-for-the-filesystems-metric.png)

**Figure 6.** Retrieving the File System ID associated with an existing file share using the GET REST API.

#### Step 2: Retrieve Historical Capacity Metrics

Once you have the File System ID, use the file system capacity metrics REST API to retrieve historical capacity information.

In Postman:

1. Locate the file system capacity metrics history GET operation.
2. Enter the required systemId.
3. Provide the File System ID retrieved in Step 1.
4. Configure the time range and other required query parameters.
5. Click Send to retrieve the historical capacity metrics.

The API response provides capacity measurements that can be used to analyze storage consumption over time.

Figure 7 shows an example of retrieving historical file system capacity metrics.

![](/img/get-capacity-history-from-a-filesystem.png)

**Figure 7.** Retrieving historical file system capacity metrics using the File System ID associated with an existing file share.

## Conclusion

Throughout this third of three-part blog series, I've demonstrated how Postman simplifies working with HPE GreenLake REST APIs without requiring extensive programming experience.

In **Part 1**, I established authentication using OAuth 2.0 client credentials, configured Postman environments, and imported API specifications to prepare our API collection.

In **Part 2**, I extended those capabilities to explore HPE Alletra Storage MP X10000 Object Storage APIs.

In **Part 3**, I continued to extend those capabilities to explore HPE Alletra Storage MP X10000 File Storage APIs, demonstrating how to:

* Create and configure file share with the required access control and capacity limit.
* List the existing file shares using proper filtering.
* Delete the identified file share.
* Retrieve historical file system capacity metrics to monitor storage consumption and investigate capacity trends.

Through practical examples, I demonstrated how to create and discover file shares, identify their associated file systems, and retrieve historical capacity information. These operations illustrate how REST APIs simplify storage management and provide programmatic access to valuable operational data.

By building on the authentication and API configuration established in earlier articles, you can extend these examples to automate storage provisioning, monitor capacity utilization, and integrate storage management into your existing workflows.
