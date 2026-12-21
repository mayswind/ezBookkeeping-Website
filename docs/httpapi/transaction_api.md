---
title: Transaction API
---

# Transaction API

## Common Data Structure

**TransactionType**

| Value | Type | Description |
| --- | --- | --- |
| `1` | `integer` | Balance Modification |
| `2` | `integer` | Income |
| `3` | `integer` | Expense |
| `4` | `integer` | Transfer |

**TransactionInfoResponse**

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Transaction ID |
| `timeSequenceId` | `string` | Transaction time sequence ID |
| `type` | `TransactionType` | Transaction type |
| `categoryId` | `string` | Transaction category ID |
| `category` | `TransactionCategoryInfoResponse` | Transaction category object |
| `time` | `integer` | Transaction unix time |
| `utcOffset` | `integer` | Transaction time zone offset (minutes) |
| `sourceAccountId` | `string` | Source account ID |
| `sourceAccount` | `AccountInfoResponse` | Source account object |
| `destinationAccountId` | `string` | Destination account ID |
| `destinationAccount` | `AccountInfoResponse` | Destination account object |
| `sourceAmount` | `integer` | Source amount (Supports up to two decimals. For example, a value of `1234` represents an amount of `12.34`) |
| `destinationAmount` | `integer` | Destination amount (Supports up to two decimals. For example, a value of `1234` represents an amount of `12.34`) |
| `hideAmount` | `boolean` | Whether to hide the amount |
| `tagIds` | `string[]` | Transaction tag IDs |
| `tags` | `TransactionTagInfoResponse[]` | Transaction tag objects |
| `pictures` | `TransactionPictureInfoBasicResponse[]` | Transaction picture list |
| `comment` | `string` | Transaction description |
| `notes` | `string` | Transaction notes |
| `geoLocation` | `TransactionGeoLocationResponse` | Transaction geographic location |
| `editable` | `boolean` | Whether the transaction is editable |

**TransactionPictureInfoBasicResponse**

| Field | Type | Description |
| --- | --- | --- |
| `pictureId` | `string` | Transaction picture ID |
| `originalUrl` | `string` | Transaction picture URL |

**TransactionGeoLocationRequest**

| Field | Type | Description |
| --- | --- | --- |
| `latitude` | `float` | Latitude |
| `longitude` | `float` | Longitude |

**TransactionGeoLocationResponse**

| Field | Type | Description |
| --- | --- | --- |
| `latitude` | `float` | Latitude |
| `longitude` | `float` | Longitude |

## Retrieve transaction data based on specified query criteria (with pagination support)

**API Path**

`transactions/list.json`

**HTTP Method**

`GET`

**Request Header**

| Header | Description |
| --- | --- |
| `X-Timezone-Name` | IANA time zone name |
| `X-Timezone-Offset` | Time zone offset (minutes) |

**Request Parameters**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `integer` | Optional | Filter transaction by transaction type (`1`: Balance modification, `2`: Income, `3`: Expense, `4`: Transafer) |
| `category_ids` | `string` | Optional | Filter transaction by transaction category IDs (separated by `,`) |
| `account_ids` | `string` | Optional | Filter transaction by account IDs (separated by `,`) |
| `tag_filter` | `string` | Optional | Filter transactions by tags (multiple tag groups are supported, separate groups with `;`. Each tag group uses the format `type:tag_id1,tag_id2,...` where `type` defines the filter mode, `0`: transaction contains all tags in the group, `1`: transaction contains any tag in the group, `2`: transaction does not contain all tags in the group, `3`: transaction does not contain any tag in the group) |
| `amount_filter` | `string` | Optional | Filter transaction by amount (Supports up to two decimals. For example, a value of `1234` represents an amount of `12.34`. Greater than amount: `gt:{amount}`, Less than amount: `lt:{amount}`, Equal amount: `eq:{amount}`, Not equal amount: `ne:{amount}`, Between two amounts: `bt:{min_amount}:{max_amount}`, Not between two amounts: `ne:{min_amount}:{max_amount}`) |
| `keyword` | `string` | Optional | Filter transaction by keyword |
| `match_mode` | `integer` | Optional | Match mode for keyword search (`0`: Database default setting, `1`: Ignore case) |
| `must_have_pictures` | `boolean` | Optional | Whether to only get transactions with pictures |
| `max_time` | `integer` | Optional | The maximum time sequence ID (Set to `0` if you want to get the latest transactions) |
| `min_time` | `integer` | Optional | The minimum time sequence ID |
| `page` | `integer` | Optional | Speicifed page number |
| `count` | `integer` | Required | The count of transactions per page (maximum is `50`) |
| `with_count` | `boolean` | Optional | Whether to get the total count of all transactions |
| `with_pictures` | `boolean` | Optional | Whether to get the picture IDs |
| `trim_account` | `boolean` | Optional | Whether to get the account ID instead of account object |
| `trim_category` | `boolean` | Optional | Whether to get the transaction category ID instead of category object |
| `trim_tag` | `boolean` | Optional | Whether to get the tag IDs instead of tag object |

**Response Data Structure**

`TransactionInfoPageWrapperResponse`

| Field | Type | Description |
| --- | --- | --- |
| `items` | `TransactionInfoResponse[]` | The transaction list |
| `nextTimeSequenceId` | `integer` | The next cursor (`max_time` parameter) when requesting older data |
| `totalCount` | `integer` | The total count of transactions |

## Retrieve all transaction data matching the specified query criteria

**API Path**

`transactions/list/all.json`

**HTTP Method**

`GET`

**Request Header**

| Header | Description |
| --- | --- |
| `X-Timezone-Name` | IANA time zone name |
| `X-Timezone-Offset` | Time zone offset (minutes) |

**Request Parameters**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `integer` | Optional | Filter transaction by transaction type (`1`: Balance modification, `2`: Income, `3`: Expense, `4`: Transafer) |
| `category_ids` | `string` | Optional | Filter transaction by transaction category IDs (separated by `,`) |
| `account_ids` | `string` | Optional | Filter transaction by account IDs (separated by `,`) |
| `tag_filter` | `string` | Optional | Filter transactions by tags (multiple tag groups are supported, separate groups with `;`. Each tag group uses the format `type:tag_id1,tag_id2,...` where `type` defines the filter mode, `0`: transaction contains all tags in the group, `1`: transaction contains any tag in the group, `2`: transaction does not contain all tags in the group, `3`: transaction does not contain any tag in the group) |
| `amount_filter` | `string` | Optional | Filter transaction by amount (Supports up to two decimals. For example, a value of `1234` represents an amount of `12.34`. Greater than amount: `gt:{amount}`, Less than amount: `lt:{amount}`, Equal amount: `eq:{amount}`, Not equal amount: `ne:{amount}`, Between two amounts: `bt:{min_amount}:{max_amount}`, Not between two amounts: `ne:{min_amount}:{max_amount}`) |
| `keyword` | `string` | Optional | Filter transaction by keyword |
| `match_mode` | `integer` | Optional | Match mode for keyword search (`0`: Database default setting, `1`: Ignore case) |
| `must_have_pictures` | `boolean` | Optional | Whether to only get transactions with pictures |
| `start_time` | `integer` | Optional | Transaction list start time (unix time) |
| `end_time` | `integer` | Optional | Transaction list end time (unix time) |
| `with_pictures` | `boolean` | Optional | Whether to get the picture IDs |
| `trim_account` | `boolean` | Optional | Whether to get the account ID instead of account object |
| `trim_category` | `boolean` | Optional | Whether to get the transaction category ID instead of category object |
| `trim_tag` | `boolean` | Optional | Whether to get the tag IDs instead of tag object |

**Response Data Structure**

`TransactionInfoResponse[]`

## Retrieve a single transaction

**API Path**

`transactions/get.json`

**HTTP Method**

`GET`

**Request Header**

| Header | Description |
| --- | --- |
| `X-Timezone-Name` | IANA time zone name |
| `X-Timezone-Offset` | Time zone offset (minutes) |

**Request Parameters**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` | Required | Transaction ID |
| `with_pictures` | `boolean` | Optional | Whether to get the picture IDs |
| `with_notes` | `boolean` | Optional | Whether to include transaction notes. The `notes` field is omitted if no notes have ever been saved for the transaction |
| `trim_account` | `boolean` | Optional | Whether to get the account ID instead of account object |
| `trim_category` | `boolean` | Optional | Whether to get the transaction category ID instead of category object |
| `trim_tag` | `boolean` | Optional | Whether to get the tag IDs instead of tag object |

**Response Data Structure**

`TransactionInfoResponse`

## Add a new transaction

**API Path**

`transactions/add.json`

**HTTP Method**

`POST`

**Request Header**

| Header | Description |
| --- | --- |
| `X-Timezone-Name` | IANA time zone name |
| `X-Timezone-Offset` | Time zone offset (minutes) |

**Request Body Content-Type**

`application/json`

**Request Data Structure**

`TransactionCreateRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `TransactionType` | Required | Transaction type |
| `categoryId` | `string` | Required | Transaction category (secondary category) ID |
| `time` | `integer` | Required | Transaction unix time |
| `utcOffset` | `integer` | Required | Transaction time zone offset (minutes) |
| `sourceAccountId` | `string` | Required | Source account (an account without sub-accounts or a sub-account) ID |
| `destinationAccountId` | `string` | Optional | Destination account (an account without sub-accounts or a sub-account) ID |
| `sourceAmount` | `integer` | Required | Source amount (Supports up to two decimals. For example, a value of `1234` represents an amount of `12.34`) |
| `destinationAmount` | `integer` | Optional | Destination amount (Supports up to two decimals. For example, a value of `1234` represents an amount of `12.34`) |
| `hideAmount` | `boolean` | Optional | Whether to hide the amount |
| `tagIds` | `string[]` | Optional | Transaction tag IDs |
| `pictureIds` | `string[]` | Optional | Transaction picture IDs |
| `comment` | `string` | Optional | Transaction description |
| `notes` | `string` | Optional | Transaction notes |
| `geoLocation` | `TransactionGeoLocationRequest` | Optional | Transaction geographic location |

## Modify transaction

**API Path**

`transactions/modify.json`

**HTTP Method**

`POST`

**Request Header**

| Header | Description |
| --- | --- |
| `X-Timezone-Name` | IANA time zone name |
| `X-Timezone-Offset` | Time zone offset (minutes) |

**Request Body Content-Type**

`application/json`

**Request Data Structure**

`TransactionModifyRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` | Required | Transaction ID |
| `type` | `TransactionType` | Required | Transaction type |
| `categoryId` | `string` | Optional | Transaction category (secondary category) ID. This field is not required only when updating a "Balance Modification" transaction, and it is required for all other transaction types |
| `time` | `integer` | Required | Transaction unix time |
| `utcOffset` | `integer` | Required | Transaction time zone offset (minutes) |
| `sourceAccountId` | `string` | Required | Source account (an account without sub-accounts or a sub-account) ID |
| `destinationAccountId` | `string` | Optional | Destination account (an account without sub-accounts or a sub-account) ID |
| `sourceAmount` | `integer` | Required | Source amount (Supports up to two decimals. For example, a value of `1234` represents an amount of `12.34`) |
| `destinationAmount` | `integer` | Optional | Destination amount (Supports up to two decimals. For example, a value of `1234` represents an amount of `12.34`) |
| `hideAmount` | `boolean` | Optional | Whether to hide the amount |
| `tagIds` | `string[]` | Optional | Transaction tag IDs |
| `pictureIds` | `string[]` | Optional | Transaction picture IDs |
| `comment` | `string` | Optional | Transaction description |
| `notes` | `string` | Optional | Transaction notes |
| `geoLocation` | `TransactionGeoLocationRequest` | Optional | Transaction geographic location |

## Delete transaction

**API Path**

`transactions/delete.json`

**HTTP Method**

`POST`

**Request Header**

| Header | Description |
| --- | --- |
| `X-Timezone-Name` | IANA time zone name |
| `X-Timezone-Offset` | Time zone offset (minutes) |

**Request Body Content-Type**

`application/json`

**Request Data Structure**

`TransactionDeleteRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` | Required | Transaction ID |
