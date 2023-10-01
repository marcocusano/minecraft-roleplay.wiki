# Tables and Structure
The following tables defines the Database Structure to store your data from the [Roleplay Management System](#) (Web Application) and from the [Roleplay Engine](#) (Minecraft Plugin).
- `Length` not specified means that will be managed automatically by MySQL/MariaDB.
- Empty `Default Value` means that you must populate that key, while running a query. Null `Default Value` means that is a nor optional key.
- Empty `Accepted Values` means that you can add any TypeOf value.
- `AUTO_INCREMENT` means that the key is a `PRIMARY_KEY`.


***


## roleplay_bank_operations
This table contains each Bank Operation executed by a Player or a Company.
| **Key**        | **TypeOf** | **Length** | **Default Value** | **Accepted Values**                        | **Extra**         |
|----------------|------------|------------|-------------------|-----------------------------------------------------|-------------------|
| id             | bigint     |            |                   |                                                     | AUTO_INCREMENT    |
| type           | varchar    | 10         |                   | `ATM` `CASH` `CHECK` `DEPOSIT` `RECEIPT` `TRANSFER` |                   |
| sender_type    | varchar    | 10         |                   | `SERVER` `CITIZEN` `COMPANY`                        |                   |
| sender_id      | int        |            | null              | `roleplay_companies.id` `roleplay_players.id`       |                   |
| receiver_type  | varchar    | 10         |                   | `SERVER` `CITIZEN` `COMPANY`                        |                   |
| receiver_id    | int        |            | null              | `roleplay_companies.id` `roleplay_players.id`       |                   |
| payment_method | varchar    | 10         | null              | `CASH` `CARD` `PHONE`                               |                   |
| card_id        | int        |            | null              | `roleplay_bank_cards.id`                            |                   |
| description    | varchar    | 150        | null              |                                                     |                   |
| amount         | double     |            |                   |                                                     |                   |
| creation_date  | datetime   |            | CURRENT_TIMESTAMP |                                                     | DEFAULT_GENERATED |
| updated_date   | datetime   |            | null              |                                                     |                   |
| updated_by     | int        |            |                   | `roleplay_companies.id` or `roleplay_players.id`    |                   |
| status         | tinyint    | 1          | 0                 | `-1` `0` `1`                                        |                   |

### Keys

* `id`: Generate an unique TRN of the bank operation. The TRN is generated using the following format: `YYYYMMDD+<PLAYER_ID>+<Random 10-99>`

* `type`: Category for your bank operation:

| **Value** | **Description**                                                            |
|-----------|----------------------------------------------------------------------------|
| ATM       | Withdraw Player moneys or Company moneys from an ATM.                      |
| CASH      | Trade between Players of cash moneys                                       |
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


***


## roleplay_companies
Each company of your Roleplay. You can create infinite activities
| **Key**         | **TypeOf** | **Length** | **Default Value** | **Accepted Values**   | **Extra**                 |
|-----------------|------------|------------|-------------------|-----------------------|---------------------------|
| id              | int        |            |                   |                       | AUTO_INCREMENT            |
| parent_id       | int        |            |                   | `self.id`             |                           |
| player_id       | int        |            |                   | `roleplay_players.id` |                           |
| luckperms       | json       |            | null              |                       |                           |
| name            | varchar    | 50         | null              |                       |                           |
| description     | text       |            | null              |                       |                           |
| announcements   | json       |            | null              |                       |                           |
| location        | json       |            | null              |                       |                           |
| icon            | varchar    | 50         | null              |                       |                           |
| avatar          | varchar    | 100        | null              |                       |                           |
| banner          | varchar    | 100        | null              |                       | DEFAULT_GENERATED         |
| creation_date   | datetime   |            | null              |                       |                           |
| is_gov          | tinyint    | 1          | 0                 |                       | Is a Governative Company? |
| is_pd           | tinyint    | 1          | 0                 |                       | Is a Police Department?   |
| is_master       | tinyint    | 1          | 0                 |                       | Is an Admin Company?      |
| balance         | double     |            | 0                 |                       |                           |


### Keys

- `id`: Primary Key to identify a Company by the Web Application. The Minecraft Plugin will use the `luckperms` object instead.
- `parent_id`: Used to define a Sub-Company. For example if you've a Governative Main Company, you should create an unique bank system managed by the Government. Also, you should apply the flag `is_gov` and/or `is_pd` in order to let it works properly.
- `owner_id`: Define the Director/Leader of the Company. You must use a `roleplay_players.id` to let the Player inherits all Company roles or leave it to `null` for an abstract entity.
- `luckperms`: JSON Data Structure that can be used to bind your Company to [LuckPerms](https://www.luckperms.net/) as following:

| **Key** | **Description**                                                                                                                                                                                                                                                 |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| group   | Key generated by [LuckPerms](https://www.luckperms.net/) while creating a new Group in `luckperms_groups` table. Allows you to bind a Company to a specific Group that can be used to auto-customize prefix and suffix as LuckPerms do by using the Web Editor. |
| prefix  | Allows you to customize the Prefix of a specified Company Group directly from the Web Application.                                                                                                                                                              |
| suffix  | Allows you to customize the Suffix of a specified Company Group directly from the Web Application.                                                                                                                                                              |

- `name`: Company's name
- `description`: Company's description.
- `announcements`: Still under development, will be documented soon!
- `location`: JSON object that contains X, Y and Z coordinates to locate that company. Minecraft [Roleplay Engine](#) plugin is directly connected to send the command `/compass start X Y Z` of [GPS Minecraft Plugin](https://www.spigotmc.org/resources/gps-1-9-1-20-global-positioning-system-for-your-server.53672/). In the future the `location` structure will be changed to an Address Management.
- `icon`: Fontawesome icon that will be used from the Web Application to generate a Custom Menu.
- `avatar`: String Hash of the file uploaded using the Web Application, stored in `/app/assets/images/companies/avatar-<hash>.jpg`
- `banner`: String Hash of the file uploaded using the Web Application, stored in `/app/assets/images/companies/banner-<hash>.jpg`
- `creation_date`: Automatically generated when creating a new Company.
- `is_gov`: Define if the Company is a Governative Company. If 1 the company could be the Main Government or a Governative sub Company. Allows you to use one Bank account.
- `is_pd`: Define if the Company is a Governative Company and specificly a Police Department (FDO for Italians Knowledge)
- `is_master`: Define if the Company is a protected Company. For example, a Bank Company would never be raidable as Attorney's Companies.
- `balance`: The Company's balance amount.


***


## roleplay_company_employees
COMING SOON!


***


## roleplay_company_logs
COMING SOON!


***


## roleplay_company_log_reviews
COMING SOON!


***


## roleplay_company_roles
COMING SOON!


***


## roleplay_company_role_permissions
COMING SOON!


***


## roleplay_players
COMING SOON!


***


## roleplay_player_documents
COMING SOON!


***


## roleplay_player_sessions
COMING SOON!


***


# FAQ
**Why every table is using the `roleplay_<tableName>` prefix?**
> You must use your own prefix while hosting web projects to prevent SQL Injections and other kind of attacks to your server.\
Including a prefix into your Database Structure its aa good start. The Default `roleplay` prefix can be configured from the `/app/.ENV` for the Web Application main folder and from the `/plugins/Roleplay Engine/config.yml` for the Roleplay Engine Minecraft Plugin.


***


# Manual SQL Import
This SQL will be updated onDatabaseStructureChange ;-)
