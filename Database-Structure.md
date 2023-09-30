Here you can find the whole Database structure to save your data from the [Minecraft Roleplay](#) app and from the [Roleplay Engine plugin](#)

# Tables and Structure

## roleplay_bank_operations
| **Key**        | **TypeOf** | **Length** | **Default Value** | **Accepted Values**                   | **Extra**         |
|----------------|------------|------------|-------------------|---------------------------------------|-------------------|
| id             | bigint     |            |                   |                                       | AUTO_INCREMENT    |
| type           | varchar    | 10         |                   | ATM CHECK DEPOSIT RECEIPT TRANSFER    |                   |
| sender_type    | varchar    | 10         |                   | SERVER CITIZEN COMPANY                |                   |
| sender_id      | int        |            | null              | COMPANY_ID PLAYER_ID                  |                   |
| receiver_type  | varchar    | 10         |                   | SERVER CITIZEN COMPANY                |                   |
| receiver_id    | int        |            | null              | COMPANY_ID or PLAYER_ID               |                   |
| payment_method | varchar    | 10         | null              | CASH CARD PHONE                       |                   |
| card_id        | int        |            | null              | CARD_ID                               |                   |
| description    | varchar    | 150        | null              |                                       |                   |
| amount         | double     |            |                   |                                       |                   |
| creation_date  | datetime   |            | CURRENT_TIMESTAMP |                                       | DEFAULT_GENERATED |
| updated_date   | datetime   |            | null              |                                       |                   |
| updated_by     | int        |            |                   | COMPANY_ID or PLAYER_ID               |                   |
| status         | tinyint    | 1          | 0                 | -1 0 1                                |                   |

### Structure

* `id`: Used to generate an unique TRN of the bank operation.

* `type`: Category for your bank operation:

| **Value** | **Description**                                                            |
|-----------|----------------------------------------------------------------------------|
| ATM       | Withdraw Player moneys or Company moneys from an ATM.                      |
| CHECK     | Payment with a check, should be confirmed or denied from a Bank Employee.  |
| DEPOSIT   | Deposit cash moneys using an ATM or from a Bank Employee.                  |
| RECEIPT   | Payment executed by a Seller of any kind.                                  |
| TRANSFER  | Payment executed by a Player and confirmed or denied from a Bank Employee. |

* `sender_type`: Who made the payment

| **Value** | **Description** |
|-----------|-----------------|
| SERVER    | Abstract Entity |
| CITIZEN   | Player Entity   |
| COMPANY   | Company Entity  |

* `sender_id:` the ID of the Entity that made the payment (ID from `rolecraft_users`, `rolecraft_companies` or `NULL` for abstract usage.

* `receiver_type`: Who is receiving the payment

| **Value** | **Description** |
|-----------|-----------------|
| SERVER    | Abstract Entity |
| CITIZEN   | Player Entity   |
| COMPANY   | Company Entity  |

* `receiver_id:` the ID of the Entity that will receive the moneys (ID from `rolecraft_users`, `rolecraft_companies` or `NULL` for abstract usage.

* `payment_method:` This payment has been payed using a specific method

| **Value** | **Description**            |
|-----------|----------------------------|
| CASH      | Money Cash                 |
| CARD      | Using a Debit/Credit Card  |
| PHONE     | Using an App on your Phone |
| _NULL_    | For an abstract usage      |

* `card_id:` ID from rolecraft_bank_cards

* `description:` Payment reason or description. Can be used to specify the products/services or bank transfer/check reason.

* `amount:` Amount value payed/received.

* `creation_date:` Date of the payment creation

* `updated_date:` Last update to the transaction. Used during a Check / Bank Transfer confirmation

* `updated_by:` Player `ID` from `roleplay_users` that made the last update to the transaction. Should be the Bank Employee User ID.

* `status:` Status of the current transaction.

| **Value** | **Description**                                                        |
|-----------|------------------------------------------------------------------------|
| -1        | Payment denied                                                         |
| 0         | Payment still in pending. Usually must be confirmed by a Bank Employee |
| 1         | Payment confirmed                                                      |

## roleplay_companies

## roleplay_company_employees

## roleplay_company_logs

## roleplay_company_log_reviews

## roleplay_company_roles

## roleplay_company_role_permissions

## roleplay_users

## roleplay_user_sessions

# FAQ
> - **Why every table is using the `roleplay_<tableName>` prefix?**\

You must use your own prefix while hosting web projects to prevent SQL Injections and other kind of attacks to your server.\
Including a prefix into your Database Structure its aa good start. The Default `roleplay` prefix can be configured from the `/app/.ENV` for the Web Application main folder and from the `/plugins/Roleplay Engine/config.yml` for the Roleplay Engine Minecraft Plugin.


***


# Manual SQL Imports