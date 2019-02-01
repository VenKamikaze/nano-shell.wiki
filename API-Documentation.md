The available nano-shell functions are listed below.


## Functions
* [account_create](#account_create)
* [accounts_create](#accounts_create)
* [allow_unsafe_commands](#allow_unsafe_commands)
* [available_supply](#available_supply)
* [block_count](#block_count)
* [block_info](#block_info)
* [block_info_account_balance](#block_info_account_balance)
* [block_info_amount](#block_info_amount)
* [block_info_amount_mnano](#block_info_amount_mnano)
* [block_info_previous_hash](#block_info_previous_hash)
* [bootstrap_lazy](#bootstrap_lazy)
* [bootstrap_status](#bootstrap_status)
* [broadcast_block](#broadcast_block)
* [changerep_block](#changerep_block)
* [check_dependencies](#check_dependencies)
* [__create_changerep_block_privkey](#__create_changerep_block_privkey)
* [__create_open_block_privkey](#__create_open_block_privkey)
* [__create_open_block_wallet](#__create_open_block_wallet)
* [__create_receive_block_privkey](#__create_receive_block_privkey)
* [__create_send_block_privkey](#__create_send_block_privkey)
* [debug](#debug)
* [determine_network](#determine_network)
* [error](#error)
* [__find_dependency](#__find_dependency)
* [generate_spam_and_broadcast](#generate_spam_and_broadcast)
* [generate_spam_and_broadcast_until_stopped](#generate_spam_and_broadcast_until_stopped)
* [generate_spam_sends_to_file](#generate_spam_sends_to_file)
* [__generate_spam_send_to_file](#__generate_spam_send_to_file)
* [generate_work](#generate_work)
* [get_account_info](#get_account_info)
* [get_account_pending](#get_account_pending)
* [get_account_public_key](#get_account_public_key)
* [get_account_representative](#get_account_representative)
* [get_balance_from_account](#get_balance_from_account)
* [get_frontier_hash_from_account](#get_frontier_hash_from_account)
* [get_nano_functions_md5sum](#get_nano_functions_md5sum)
* [get_nano_version_major](#get_nano_version_major)
* [get_nano_version_minor](#get_nano_version_minor)
* [get_peers](#get_peers)
* [is_integer](#is_integer)
* [is_local_and_remote_block_counts_similar](#is_local_and_remote_block_counts_similar)
* [is_node_up](#is_node_up)
* [is_version_equal_or_greater](#is_version_equal_or_greater)
* [nano_shell_help](#nano_shell_help)
* [__nano_shell_help_detail](#__nano_shell_help_detail)
* [__nano_shell_help_parameters](#__nano_shell_help_parameters)
* [nano_statistics](#nano_statistics)
* [nano_version](#nano_version)
* [nano_version_number](#nano_version_number)
* [open_block](#open_block)
* [pending_exists](#pending_exists)
* [print_warning](#print_warning)
* [query_deterministic_keys](#query_deterministic_keys)
* [query_deterministic_keys_text](#query_deterministic_keys_text)
* [raw_to_mnano](#raw_to_mnano)
* [receive_block](#receive_block)
* [remote_block_count](#remote_block_count)
* [remote_block_count_mynanoninja](#remote_block_count_mynanoninja)
* [remote_block_count_nanocrawler](#remote_block_count_nanocrawler)
* [remote_block_count_nanomeltingice](#remote_block_count_nanomeltingice)
* [remote_block_count_nanonodeninja](#remote_block_count_nanonodeninja)
* [remote_block_count_nanowatch](#remote_block_count_nanowatch)
* [search_pending](#search_pending)
* [send_block](#send_block)
* [stop_node](#stop_node)
* [strip_block](#strip_block)
* [trim](#trim)
* [unregex](#unregex)
* [update_nano_functions](#update_nano_functions)
* [wallet_balances](#wallet_balances)
* [wallet_change_seed](#wallet_change_seed)
* [wallet_change_seed_text](#wallet_change_seed_text)
* [wallet_contains](#wallet_contains)
* [wallet_create](#wallet_create)
* [wallet_export](#wallet_export)
* [wallet_frontiers](#wallet_frontiers)
* [work_peer_add](#work_peer_add)
* [work_peer_clear_all](#work_peer_clear_all)
* [work_peer_list](#work_peer_list)


## account_create  

```
===========================================================
Function Name: account_create
-----------------------------------------------------------
Description:  Create a single account in given wallet.
  Note: enables work generation by default.
-----------------------------------------------------------
RPC call(s) used:  accounts_create:wallet:count:work
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID to create the account within
===========================================================
```


## accounts_create  

```
===========================================================
Function Name: accounts_create
-----------------------------------------------------------
Description:  Adds given number of new accounts to wallet.
  This is generated in a deterministic way based on the 
  seed associated with your wallet.
-----------------------------------------------------------
RPC call(s) used:  accounts_create:wallet:count:work
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID to create the accounts within
 (2) Parameter is MANDATORY
 (2) Valid values:   <$count> 
 (2) Description: 
  The number of new accounts to generate
 (3) Parameter is OPTIONAL
 (3) Valid values:   <$workgen_boolean> 
 (3) Description: 
  Set to true to enable work generation by default after
  creating accounts. Default is false.
===========================================================
```


## allow_unsafe_commands  

```
===========================================================
Function Name: allow_unsafe_commands
-----------------------------------------------------------
Description:  Many of the functions in this script require a special environment
  variable to be set before they will function.
  Outputs '1' if NANO_UNSAFE_COMMANDS environment variable equals 1, otherwise outputs '0'
  If you wish to use commands that could cause loss of funds due to misuse
  then run 'export NANO_UNSAFE_COMMANDS=1' to enable these functions.
-----------------------------------------------------------
Parameters:
None
===========================================================
```


## available_supply  

```
===========================================================
Function Name: available_supply
-----------------------------------------------------------
Description:  Show the total circulating supply on the nano network
-----------------------------------------------------------
RPC call(s) used:  available_supply
-----------------------------------------------------------
Returns:  Number
-----------------------------------------------------------
Parameters:
None
===========================================================
```


## block_count  

```
===========================================================
Function Name: block_count
-----------------------------------------------------------
Description:  Show the checked (valid or processed) and unchecked (invalid or queued) total blocks known to the node
-----------------------------------------------------------
RPC call(s) used:  block_count
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
None
===========================================================
```


## block_info  

```
===========================================================
Function Name: block_info
-----------------------------------------------------------
Description:  Get full block information for the given block hash
-----------------------------------------------------------
RPC call(s) used:  block:hash
-----------------------------------------------------------
Returns:  JSON from the node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$hash> 
 (1) Description: 
  The block hash to retrieve detail about
===========================================================
```


## block_info_account_balance  

```
===========================================================
Function Name: block_info_account_balance
-----------------------------------------------------------
Description:  Get the balance of the account that published block
  with the given hash
  after the balance would be added to the account
-----------------------------------------------------------
RPC call(s) used:  block:hash
-----------------------------------------------------------
Returns:  Number (account balance)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$hash> 
 (1) Description: 
  The block hash to 
===========================================================
```


## block_info_amount  

```
===========================================================
Function Name: block_info_amount
-----------------------------------------------------------
Description:  Determines the balance being transferred in the
  given block hash
-----------------------------------------------------------
RPC call(s) used:  block:hash
-----------------------------------------------------------
Returns:  Number (block balance in raw)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$hash> 
 (1) Description: 
  The block hash to query
===========================================================
```


## block_info_amount_mnano  

```
===========================================================
Function Name: block_info_amount_mnano
-----------------------------------------------------------
Description:  Determines the balance being transferred in the
  given block hash
-----------------------------------------------------------
RPC call(s) used:  block:hash
-----------------------------------------------------------
Returns:  Number (block balance in MNano)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$hash> 
 (1) Description: 
  The block hash to query
===========================================================
```


## block_info_previous_hash  

```
===========================================================
Function Name: block_info_previous_hash
-----------------------------------------------------------
Description:  Get the block hash immediately before the given one
-----------------------------------------------------------
RPC call(s) used:  block:hash
-----------------------------------------------------------
Returns:  Hash
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$hash> 
 (1) Description: 
  The block hash to retrieve the predecessor for
===========================================================
```


## bootstrap_lazy  

```
===========================================================
Function Name: bootstrap_lazy
-----------------------------------------------------------
Description:  Initiates a lazy bootstrapping attempt
-----------------------------------------------------------
RPC call(s) used:  bootstrap_lazy
-----------------------------------------------------------
Returns:  Text (started) or empty if failure
-----------------------------------------------------------
Parameters:
None
===========================================================
```


## bootstrap_status  

```
===========================================================
Function Name: bootstrap_status
-----------------------------------------------------------
Description:  Shows bootstrap status
  (unstable RPC call - may not be
  available in future version)
-----------------------------------------------------------
RPC call(s) used:  bootstrap_status
-----------------------------------------------------------
Returns:  JSON from the node RPC
-----------------------------------------------------------
Parameters:
None
===========================================================
```


## broadcast_block  

```
===========================================================
Function Name: broadcast_block
-----------------------------------------------------------
Description:  Broadcast the given JSON block to the network
-----------------------------------------------------------
RPC call(s) used:  process:block
-----------------------------------------------------------
Returns:  Text (block hash) or empty on failure
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$json_block> 
 (1) Description: 
  The JSON block to broadcast.
===========================================================
```


## changerep_block  

```
===========================================================
Function Name: changerep_block
-----------------------------------------------------------
Description:  Create and broadcast a change
  representative block
  (state) on the nano network
-----------------------------------------------------------
Returns:  Text (block hash) of the broadcast change block
-----------------------------------------------------------
Parameters:
 Group (1): 
 (1) Parameter is MANDATORY
 (1) Valid values: <$private_key> 
 (1) Description: 
  The private key of the broadcasting account
 (1) Parameter is MANDATORY
 (1) Valid values: <$account> 
 (1) Description: 
  The nano account to change the representative of.
 (1) Parameter is MANDATORY
 (1) Valid values: <$representative_account> 
 (1) Description: 
  The representative account to set for
  $account
-----------------------------------------------------------
===========================================================
```


## check_dependencies  

```
===========================================================
Function Name: check_dependencies
-----------------------------------------------------------
Description:  Checks if dependencies required by nano-shell can be found
  If not, will echo to stderr a message indicating which dependency
  Could not be found, and returns a unique error code
-----------------------------------------------------------
Returns:  Text to stderr if dependency missing and return code (0 is success)
-----------------------------------------------------------
Parameters:
===========================================================
```


## __create_changerep_block_privkey  

```
===========================================================
Function Name: __create_changerep_block_privkey
-----------------------------------------------------------
Description:  (Internal function)
  Creates a change representative block (state)
  for <$dest_account_address>
  but does not broadcast it to the network
  Stores resulting block hash in variable $BLOCK_HASH
-----------------------------------------------------------
RPC call(s) used:  account_info:account
  account_representative:account
  block_create:type:key:account:link:previous:balance:representative
-----------------------------------------------------------
Returns:  JSON from node RPC (change representative block)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$private_key> 
 (1) Description: 
  The private key for the <$dest_account_address>
 (2) Parameter is MANDATORY
 (2) Valid values:   <$dest_account_address> 
 (2) Description: 
  The nano account address to change
  the <$representative> for.
 (3) Parameter is MANDATORY
 (3) Valid values:   <$representative> 
 (3) Description: 
  The representative to set
  for <$dest_account_address>
===========================================================
```


## __create_open_block_privkey  

```
===========================================================
Function Name: __create_open_block_privkey
-----------------------------------------------------------
Description:  (Internal function)
  Creates an open block (state)
  to pocket funds from an existing SOURCE block
  but does not broadcast it to the network
  Stores resulting block hash in variable $BLOCK_HASH
-----------------------------------------------------------
RPC call(s) used:  account_info:account
  block:hash
  block_create:type:key:representative:source:destination:previous:balance
-----------------------------------------------------------
Returns:  JSON from node RPC (open block)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$private_key> 
 (1) Description: 
  The private key of the broadcasting account
 (2) Parameter is MANDATORY
 (2) Valid values:   <$source_block_hash> 
 (2) Description: 
  The source block hash to pocket
 (3) Parameter is MANDATORY
 (3) Valid values:   <$dest_account_address> 
 (3) Description: 
  The destination account to receive 
  the funds into (and open the account)
 (4) Parameter is MANDATORY
 (4) Valid values:   <$representative_account> 
 (4) Description: 
  The representative to set for the 
  newly opened $dest_account_address
===========================================================
```


## __create_open_block_wallet  

```
===========================================================
Function Name: __create_open_block_wallet
-----------------------------------------------------------
Description:  (Internal function)
  Creates an open block (state)
  to pocket funds from an existing SOURCE block
  but does not broadcast it to the network
  Stores resulting block hash in variable $BLOCK_HASH
-----------------------------------------------------------
RPC call(s) used:  account_info:account
  block:hash
  block_create:type:wallet:account:representative:source:destination:previous:balance
-----------------------------------------------------------
Returns:  JSON from node RPC (open block)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID containing the nano address to open
 (2) Parameter is MANDATORY
 (2) Valid values:   <$nano_address> 
 (2) Description: 
  The nano account address to pocket the funds
 (3) Parameter is MANDATORY
 (3) Valid values:   <$source_block_hash> 
 (3) Description: 
  The source block hash to pocket
 (4) Parameter is MANDATORY
 (4) Valid values:   <$dest_account_address> 
 (4) Description: 
  The destination account to receive 
  the funds into (and open the account)
 (5) Parameter is MANDATORY
 (5) Valid values:   <$representative_account> 
 (5) Description: 
  The representative to set for the 
  newly opened $dest_account_address
===========================================================
```


## __create_receive_block_privkey  

```
===========================================================
Function Name: __create_receive_block_privkey
-----------------------------------------------------------
Description:  (Internal function)
  Creates a receive block (state)
  to pocket funds found in <$source_block_hash>
  to <$dest_account_address>
  but does not broadcast it to the network
  Stores resulting block hash in variable $BLOCK_HASH
-----------------------------------------------------------
RPC call(s) used:  account_info:account
  account_representative:account
  block:hash
  block_create:type:key:representative:source:destination:previous:balance
-----------------------------------------------------------
Returns:  JSON from node RPC (receive block)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$private_key> 
 (1) Description: 
  The private key of the sender
 (2) Parameter is MANDATORY
 (2) Valid values:   <$source_block_hash> 
 (2) Description: 
  The existing block hash on the network that
  contains the funds to pocket
 (3) Parameter is MANDATORY
 (3) Valid values:   <$dest_account_address> 
 (3) Description: 
  The destination account to receive the funds
 (4) Parameter is OPTIONAL
 (4) Valid values:   <$representative> 
 (4) Description: 
  The representative for <$dest_account_address>
===========================================================
```


## __create_send_block_privkey  

```
===========================================================
Function Name: __create_send_block_privkey
-----------------------------------------------------------
Description:  (Internal function)
  Creates a send block (state)
  to transfer <$amount_raw> from 
  <$source_account_address> to a <$dest_account_address>
  but does not broadcast it to the network
  Stores resulting block hash in variable $BLOCK_HASH
-----------------------------------------------------------
RPC call(s) used:  account_info:account
  block:hash
  account_representative:account
  block_create:type:key:source:destination:previous:balance:representative
-----------------------------------------------------------
Returns:  JSON from node RPC (send block)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$private_key> 
 (1) Description: 
  The private key of the sender
 (2) Parameter is MANDATORY
 (2) Valid values:   <$source_account_address> 
 (2) Description: 
  The account that is sending the funds
 (3) Parameter is MANDATORY
 (3) Valid values:   <$dest_account_address> 
 (3) Description: 
  The destination account to receive the funds
 (4) Parameter is MANDATORY
 (4) Valid values:   <$amount_raw> 
 (4) Description: 
  The amount of nano (RAW) to send.
===========================================================
```


## debug  

```
===========================================================
Function Name: debug
-----------------------------------------------------------
Description:  If debug flag is enabled, will output logging and stdout where used.
-----------------------------------------------------------
Parameters:
===========================================================
```


## determine_network  

```
===========================================================
Function Name: determine_network
-----------------------------------------------------------
Description:  Determines the network the node is operating
  within. It does this by looking for particular
  block hashes.
-----------------------------------------------------------
RPC call(s) used:  block:hash
-----------------------------------------------------------
Returns:  Text (PROD,BETA,OTHER)
-----------------------------------------------------------
Parameters:
===========================================================
```


## error  

```
===========================================================
Function Name: error
-----------------------------------------------------------
Description:  Prints error messages
-----------------------------------------------------------
Returns:  Text to stderr
-----------------------------------------------------------
Parameters:
===========================================================
```


## __find_dependency  

```
===========================================================
Function Name: __find_dependency
-----------------------------------------------------------
Description:  (Internal function)
  Try to find $PROG on our $PATH, otherwise attempt to find
  it in a few common places before giving up...
  Will echo the pathfile of $PROG if found, or empty+non-zero return code
-----------------------------------------------------------
Returns:  Text (path to binary executable if found) and return code (0 is success)
-----------------------------------------------------------
Parameters:
===========================================================
```


## generate_spam_and_broadcast  

```
===========================================================
Function Name: generate_spam_and_broadcast
-----------------------------------------------------------
Description:  This function generates a given number
  of blocks, and then immediately sends them.
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$private_key> 
 (1) Description: 
  The private key of the broadcasting account
 (2) Parameter is MANDATORY
 (2) Valid values:   <$account_address> 
 (2) Description: 
  The sending account address
 (3) Parameter is MANDATORY
 (3) Valid values:   <$dest_account_address> 
 (3) Description: 
  The destination account address
  to receive the spam sends.
 (4) Parameter is MANDATORY
 (4) Valid values:   <$blocks_to_create_in_batch> 
 (4) Description: 
  The number of blocks to generate per batch
  e.g. if set to 5, it will pre-generate 5 blocks
  then send all 5.
  Note: can be specified in environment variable
  named BLOCKS_TO_CREATE for backwards compatibility.
===========================================================
```


## generate_spam_and_broadcast_until_stopped  

```
===========================================================
Function Name: generate_spam_and_broadcast_until_stopped
-----------------------------------------------------------
Description:  This function will loop until interrupted
  or until a failure occurs.
  It loops running the 'generate_spam_and_broadcast' function.
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$private_key> 
 (1) Description: 
  The private key of the broadcasting account
 (2) Parameter is MANDATORY
 (2) Valid values:   <$account_address> 
 (2) Description: 
  The sending account address
 (3) Parameter is MANDATORY
 (3) Valid values:   <$dest_account_address> 
 (3) Description: 
  The destination account address
  to receive the spam sends.
 (4) Parameter is OPTIONAL
 (4) Valid values:   <$blocks_to_create_in_batch> 
 (4) Description: 
  The number of blocks to generate per batch
  e.g. if set to 5, it will pre-generate 5 blocks
  then will send all 5, and will then repeat.
  If not specified, will attempt to use
  the value set in the environment variable
  named BLOCKS_TO_CREATE, otherwise defaults to 1
===========================================================
```


## generate_spam_sends_to_file  

```
===========================================================
Function Name: generate_spam_sends_to_file
-----------------------------------------------------------
Description:  This function generates a given number 
  of blocks and writes them to a file
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$private_key> 
 (1) Description: 
  The private key of the broadcasting account
 (2) Parameter is MANDATORY
 (2) Valid values:   <$account_address> 
 (2) Description: 
  The sending account address
 (3) Parameter is MANDATORY
 (3) Valid values:   <$dest_account_address> 
 (3) Description: 
  The destination account address
 (4) Parameter is OPTIONAL
 (4) Valid values:   <$blocks_to_create_in_batch> 
 (4) Description: 
  The number of blocks to generate per batch
  e.g. if set to 5, it will generate 5 blocks
  This parameter can also be specified in environment variable
  named BLOCKS_TO_CREATE for backwards compatibility.
  If not specified, will default to 1
 (5) Parameter is OPTIONAL
 (5) Valid values:   <$block_store_file> 
 (5) Description: 
  The file that will contain the blocks generated
  If this file already exists and the associated
  $block_store_file.hash file also exists
  then nano-shell will resume generating blocks
  from the last block+hash generated in the file.
  This parameter can also be specified in environment variable
  named BLOCK_STORE for backwards compatibility.
  If not specified, will default to your $TMPDIR
  in a file named 'block_store_temp.XXXXX'
===========================================================
```


## __generate_spam_send_to_file  

```
===========================================================
Function Name: __generate_spam_send_to_file
-----------------------------------------------------------
Description:  (Internal function)
  This function generates a given number 
  of blocks and writes them to a file
  This function expects particular environment variables
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$private_key> 
 (1) Description: 
  The private key of the broadcasting account
 (2) Parameter is MANDATORY
 (2) Valid values:   <$account_address> 
 (2) Description: 
  The sending account address
 (3) Parameter is MANDATORY
 (3) Valid values:   <$dest_account_address> 
 (3) Description: 
  The destination account address
===========================================================
```


## generate_work  

```
===========================================================
Function Name: generate_work
-----------------------------------------------------------
Description:  Generate the PoW for the given block hash
-----------------------------------------------------------
RPC call(s) used:  work_generate:hash:use_peers
-----------------------------------------------------------
Returns:  Text (the work signature)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$hash> 
 (1) Description: 
  The block hash to generate work for.
 (2) Parameter is OPTIONAL
 (2) Valid values:   <$use_peers> 
 (2) Description: 
  Can be set to 0 (false) to prevent farming
  off the work generation to any work peers
===========================================================
```


## get_account_info  

```
===========================================================
Function Name: get_account_info
-----------------------------------------------------------
Description:  Query the account information for the given nano account
  Returns JSON result directly from node, no parsing/formatting applied.
-----------------------------------------------------------
RPC call(s) used:  account_info:account
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$nano_address> 
 (1) Description: 
  The nano account address to query
===========================================================
```


## get_account_pending  

```
===========================================================
Function Name: get_account_pending
-----------------------------------------------------------
Description:  Query the pending (unpocketed) blocks raw value for the given nano account
-----------------------------------------------------------
RPC call(s) used:  account_info:account
-----------------------------------------------------------
Returns:  Number
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$nano_address> 
 (1) Description: 
  The nano account address to query
===========================================================
```


## get_account_public_key  

```
===========================================================
Function Name: get_account_public_key
-----------------------------------------------------------
Description:  Show the public key for the given nano account
-----------------------------------------------------------
RPC call(s) used:  account_key:account
-----------------------------------------------------------
Returns:  Public key
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$nano_address> 
 (1) Description: 
  The nano account address to query
===========================================================
```


## get_account_representative  

```
===========================================================
Function Name: get_account_representative
-----------------------------------------------------------
Description:  Query who the representative is for the given nano account
-----------------------------------------------------------
RPC call(s) used:  account_representative:account
-----------------------------------------------------------
Returns:  Nano address
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$nano_address> 
 (1) Description: 
  The nano account address to query
===========================================================
```


## get_balance_from_account  

```
===========================================================
Function Name: get_balance_from_account
-----------------------------------------------------------
Description:  Query the balance for the given nano account
  but return only the balance of the account
-----------------------------------------------------------
RPC call(s) used:  account_info:account
-----------------------------------------------------------
Returns:  Number
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$nano_address> 
 (1) Description: 
  The nano account address to query
===========================================================
```


## get_frontier_hash_from_account  

```
===========================================================
Function Name: get_frontier_hash_from_account
-----------------------------------------------------------
Description:  Query the frontier hash for the given nano account
  (e.g. the head block/the most recent transaction known)
-----------------------------------------------------------
RPC call(s) used:  account_info:account
-----------------------------------------------------------
Returns:  Hash
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$nano_address> 
 (1) Description: 
  The nano account address to query
===========================================================
```


## get_nano_functions_md5sum  

```
===========================================================
Function Name: get_nano_functions_md5sum
-----------------------------------------------------------
Description:  Get the calculated md5sum of nano-shell
  excluding variables:
  NANO_FUNCTIONS_HASH, NODEHOST DEBUG
-----------------------------------------------------------
Returns:  md5sum of nano-shell
-----------------------------------------------------------
Parameters:
===========================================================
```


## get_nano_version_major  

```
===========================================================
Function Name: get_nano_version_major
-----------------------------------------------------------
Description:  Get the major version of the node
  e.g. if you run node v16.3
  it will return 16
-----------------------------------------------------------
Returns:  Number (major version of node)
-----------------------------------------------------------
Parameters:
===========================================================
```


## get_nano_version_minor  

```
===========================================================
Function Name: get_nano_version_minor
-----------------------------------------------------------
Description:  Get the minor version of the node
  e.g. if you run node v16.3
  it will return 3
-----------------------------------------------------------
Returns:  Number (minor version of node)
-----------------------------------------------------------
Parameters:
===========================================================
```


## get_peers  

```
===========================================================
Function Name: get_peers
-----------------------------------------------------------
Description:  Query the nodes known peers
  Returns JSON result directly from node, no parsing/formatting applied.
-----------------------------------------------------------
RPC call(s) used:  peers
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
===========================================================
```


## is_integer  

```
===========================================================
Function Name: is_integer
-----------------------------------------------------------
Description:  Check if input satisfies criteria 
  to be an integer.
-----------------------------------------------------------
Returns:  Boolean as string (true) if integer
  or false if not.
  Also function return codes are C-style
  RETVAL is 1 if error (NaN)
  or 0 if success (is integer)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$input> 
 (1) Description: 
  The input string to check.
===========================================================
```


## is_local_and_remote_block_counts_similar  

```
===========================================================
Function Name: is_local_and_remote_block_counts_similar
-----------------------------------------------------------
Description:  Query public APIs to obtain average block count
  and then compare the result to our local block count.
  Sites: Nano Crawler, Nano Node Ninja, Nano Watch
  Note: This call may break if the given site(s) change the format used
  Note:   to display blocks.
-----------------------------------------------------------
RPC call(s) used:  (non nano-node, remote calls to community run block explorers)
  block_count
-----------------------------------------------------------
Returns:  Boolean as number (0 false, 1 true)
-----------------------------------------------------------
Parameters:
 (1) Parameter is OPTIONAL
 (1) Valid values:   <$within_amount_blocks> 
 (1) Description: 
  Check if local block count from our node is within the number of blocks
  specified by this parameter (positive or negative).
  If no value specified, defaults to 0.01% of remote_block_count average.
===========================================================
```


## is_node_up  

```
===========================================================
Function Name: is_node_up
-----------------------------------------------------------
Description:  Checks if the node is running by executing a block_count RPC call
  Will echo 'Node is running' and returns 0 if UP
  Otherwise outputs an error message and returns 0 if DOWN
-----------------------------------------------------------
RPC call(s) used:  block_count
-----------------------------------------------------------
Returns:  Text and return code (0 is UP, 1 is DOWN)
-----------------------------------------------------------
Parameters:
===========================================================
```


## is_version_equal_or_greater  

```
===========================================================
Function Name: is_version_equal_or_greater
-----------------------------------------------------------
Description:  Checks if the node version of greater or equal
  to the given major and minor version parameters
-----------------------------------------------------------
Returns:  Boolean as string (true or false)
  Also uses C-style function return
  code, e.g. 0 if true, 1 if false.
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$major_number> 
 (1) Description: 
  The major version to compare
 (2) Parameter is MANDATORY
 (2) Valid values:   <$minor_number> 
 (2) Description: 
  The minor version to compare
===========================================================
```


## nano_shell_help  

```
===========================================================
Function Name: nano_shell_help
-----------------------------------------------------------
Description:  Provides help for functions provided by nano-shell.
  If you provide no arguments to this function, it will return a summary list of all available functions
  Otherwise, you can provide one (1) optional argument.
-----------------------------------------------------------
Returns:  Text
-----------------------------------------------------------
Parameters:
 (1) Parameter is OPTIONAL
 (1) Valid values:   <list,$function_name> 
 (1) Description: 
  Specify a particular function_name to retrieve detailed help on using that function_name.
  If nothing is specified, this will default to showing a summary list of all available functions.
===========================================================
```


## __nano_shell_help_detail  

```
===========================================================
Function Name: __nano_shell_help_detail
-----------------------------------------------------------
Description:  (Internal function)
  Gets the comments preceeding a function name for parsing by the help
  functions.
-----------------------------------------------------------
Parameters:
===========================================================
```


## __nano_shell_help_parameters  

```
===========================================================
Function Name: __nano_shell_help_parameters
-----------------------------------------------------------
Description:  (Internal function)
  Provides parsing of help documentation for function parameters
  where function comments match expected format.
-----------------------------------------------------------
Parameters:
===========================================================
```


## nano_statistics  

```
===========================================================
Function Name: nano_statistics
-----------------------------------------------------------
Description:  Query the node statistics, type: counters
  Returns JSON result directly from node, no parsing/formatting applied.
-----------------------------------------------------------
RPC call(s) used:  stats:counters
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
===========================================================
```


## nano_version  

```
===========================================================
Function Name: nano_version
-----------------------------------------------------------
Description:  Query the node version and max compatible protocol version
  Returns JSON result directly from node, no parsing/formatting applied.
-----------------------------------------------------------
RPC call(s) used:  version
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
===========================================================
```


## nano_version_number  

```
===========================================================
Function Name: nano_version_number
-----------------------------------------------------------
Description:  Query the node version 
  Parses the result to only show version string as Major.Minor
-----------------------------------------------------------
RPC call(s) used:  version
-----------------------------------------------------------
Returns:  Decimal version number (major.minor)
-----------------------------------------------------------
Parameters:
===========================================================
```


## open_block  

```
===========================================================
Function Name: open_block
-----------------------------------------------------------
Description:  No help available for this function.
-----------------------------------------------------------
Parameters:
===========================================================
```


## pending_exists  

```
===========================================================
Function Name: pending_exists
-----------------------------------------------------------
Description:  Determine if block with given hash is pending
-----------------------------------------------------------
RPC call(s) used:  pending_exists:hash
-----------------------------------------------------------
Returns:  Boolean as number (1 true, 0 false)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$hash> 
 (1) Description: 
  The block hash to check
===========================================================
```


## print_warning  

```
===========================================================
Function Name: print_warning
-----------------------------------------------------------
Description:  Prints a warning if using this script on the mainnet.
-----------------------------------------------------------
Parameters:
===========================================================
```


## query_deterministic_keys  

```
===========================================================
Function Name: query_deterministic_keys
-----------------------------------------------------------
Description:  For the given seed (in file) output the
  number of keys specified by index.
  This shows the first X number of accounts
  and their public/private keys on the seed.
  WARNING: Do not use this function on a shared server
  your seed could be exposed.
-----------------------------------------------------------
RPC call(s) used:  deterministic_key:seed:index
-----------------------------------------------------------
Returns:  JSON from the node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$seed_file> 
 (1) Description: 
  The file containing your plaintext seed. The
  file should consist of a single line with
  your seed in plaintext.
 (2) Parameter is MANDATORY
 (2) Valid values:   <$index> 
 (2) Description: 
  The number of accounts to show
===========================================================
```


## query_deterministic_keys_text  

```
===========================================================
Function Name: query_deterministic_keys_text
-----------------------------------------------------------
Description:  For the given seed (in text) output the
  number of keys specified by index.
  This shows the first X number of accounts
  and their public/private keys on the seed.
  WARNING: Do not use this function on a shared server
  your seed could be exposed.
-----------------------------------------------------------
RPC call(s) used:  deterministic_key:seed:index
-----------------------------------------------------------
Returns:  JSON from the node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$seed> 
 (1) Description: 
  The seed as text.
 (2) Parameter is MANDATORY
 (2) Valid values:   <$index> 
 (2) Description: 
  The number of accounts to show
===========================================================
```


## raw_to_mnano  

```
===========================================================
Function Name: raw_to_mnano
-----------------------------------------------------------
Description:  Converts from nano raw amounts into
  MNano (standard measurement unit in 2018)
-----------------------------------------------------------
Returns:  Number (MNano to two decimal places only)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$raw_nano_amount_number> 
 (1) Description: 
  The raw nano amount to convert into MNano
===========================================================
```


## receive_block  

```
===========================================================
Function Name: receive_block
-----------------------------------------------------------
Description:  Create and broadcast a receive block
  (state) on the nano network
-----------------------------------------------------------
Returns:  Text (block hash) of the broadcast receive block
  if successful.
-----------------------------------------------------------
Parameters:
 Group (1): 
 (1) Parameter is MANDATORY
 (1) Valid values: <$private_key> 
 (1) Description: 
  The private key of the broadcasting account
 (1) Parameter is MANDATORY
 (1) Valid values: <$source_block_hash> 
 (1) Description: 
  The block hash to pocket
 (1) Parameter is MANDATORY
 (1) Valid values: <$destaccount> 
 (1) Description: 
  The account to receive the funds
-----------------------------------------------------------
===========================================================
```


## remote_block_count  

```
===========================================================
Function Name: remote_block_count
-----------------------------------------------------------
Description:  Query the public APIs at three different sites and averages the result
  Sites: Nano Crawler, My Nano Ninja, Nano Watch
  Note: This call may break if the given site(s) change the format used
  Note:   to display blocks.
-----------------------------------------------------------
RPC call(s) used:  (non nano-node, remote calls to community run block explorers)
-----------------------------------------------------------
Returns:  Number (processed blocks average from remote APIs)
-----------------------------------------------------------
Parameters:
===========================================================
```


## remote_block_count_mynanoninja  

```
===========================================================
Function Name: remote_block_count_mynanoninja
-----------------------------------------------------------
Description:  Query the public API at the given site to retrieve a block count
  Note: This call may break if the given site changes the format used
  Note:   to display blocks.
  Note: Only works with the LIVE (PROD) nano network - no BETA API known.
-----------------------------------------------------------
RPC call(s) used:  (non nano-node, remote call to /api/blockcount)
-----------------------------------------------------------
Returns:  Number (processed blocks)
-----------------------------------------------------------
Parameters:
===========================================================
```


## remote_block_count_nanocrawler  

```
===========================================================
Function Name: remote_block_count_nanocrawler
-----------------------------------------------------------
Description:  Query the public API at the given site to retrieve a block count
  Note: This call may break if the given site changes the format used
  Note:   to display blocks.
  Query the public API at the given site to retrieve a block count
  Note: This call may break if the given site changes the format used
  Note:   to display blocks.
-----------------------------------------------------------
RPC call(s) used:  (non nano-node, remote call to /block_count)
  (non nano-node, remote call to /block_count)
-----------------------------------------------------------
DEPRECATED FUNCTION:  Use remote_block_count_mynanoninja instead.
-----------------------------------------------------------
Returns:  Number (processed blocks)
  Number (processed blocks)
-----------------------------------------------------------
Parameters:
===========================================================
```


## remote_block_count_nanomeltingice  

```
===========================================================
Function Name: remote_block_count_nanomeltingice
-----------------------------------------------------------
Description:  Query the public API at the given site to retrieve a block count
  Note: This call may break if the given site changes the format used
  Note:   to display blocks.
-----------------------------------------------------------
RPC call(s) used:  (non nano-node, remote call to /block_count)
-----------------------------------------------------------
DEPRECATED FUNCTION:  Use remote_block_count_nanocrawler instead.
-----------------------------------------------------------
Returns:  Number (processed blocks)
-----------------------------------------------------------
Parameters:
===========================================================
```


## remote_block_count_nanonodeninja  

```
===========================================================
Function Name: remote_block_count_nanonodeninja
-----------------------------------------------------------
Description:  Query the public API at the given site to retrieve a block count
  Note: This call may break if the given site changes the format used
  Note:   to display blocks.
-----------------------------------------------------------
RPC call(s) used:  (non nano-node, remote call to /block_count)
-----------------------------------------------------------
DEPRECATED FUNCTION:  Use remote_block_count_mynanoninja instead.
-----------------------------------------------------------
Returns:  Number (processed blocks)
-----------------------------------------------------------
Parameters:
===========================================================
```


## remote_block_count_nanowatch  

```
===========================================================
Function Name: remote_block_count_nanowatch
-----------------------------------------------------------
Description:  Query the public API at the given site to retrieve a block count
  Note: This call may break if the given site changes the format used
  Note:   to display blocks.
-----------------------------------------------------------
RPC call(s) used:  (non nano-node, remote call to /blocks/count)
-----------------------------------------------------------
Returns:  Number (processed blocks)
-----------------------------------------------------------
Parameters:
===========================================================
```


## search_pending  

```
===========================================================
Function Name: search_pending
-----------------------------------------------------------
Description:  Tells the node to search for any pending blocks for 
  any account within the given wallet
-----------------------------------------------------------
RPC call(s) used:  search_pending:wallet
-----------------------------------------------------------
Returns:  Boolean as number (1 true, 0 false) indicating if searching has started
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet to scan
===========================================================
```


## send_block  

```
===========================================================
Function Name: send_block
-----------------------------------------------------------
Description:  Create and broadcast a send block
  (state) on the nano network
-----------------------------------------------------------
Returns:  Text (block hash) of the broadcast send block
  if successful.
-----------------------------------------------------------
Parameters:
 Group (1): 
 (1) Parameter is MANDATORY
 (1) Valid values: <$private_key> 
 (1) Description: 
  The private key of the broadcasting account
 (1) Parameter is MANDATORY
 (1) Valid values: <$account> 
 (1) Description: 
  The broadcasting account (sender)
 (1) Parameter is MANDATORY
 (1) Valid values: <$destaccount> 
 (1) Description: 
  The destination account to send 
  the funds to 
 (1) Parameter is MANDATORY
 (1) Valid values: <$balance_MNano> 
 (1) Description: 
  The NANO (MNano) amount to send
  to the $destaccount
-----------------------------------------------------------
===========================================================
```


## stop_node  

```
===========================================================
Function Name: stop_node
-----------------------------------------------------------
Description:  Shuts down the nano node
-----------------------------------------------------------
RPC call(s) used:  stop
-----------------------------------------------------------
Returns:  JSON from the node RPC
-----------------------------------------------------------
Parameters:
===========================================================
```


## strip_block  

```
===========================================================
Function Name: strip_block
-----------------------------------------------------------
Description:  Parses resulting blocks and strips out leading
  colon-space-quote and trailing quote from string
-----------------------------------------------------------
Returns:  Block with stripped characters ready for 
  broadcasting or other use.
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$JSON_block_result_from_node_RPC> 
 (1) Description: 
  Block result from node RPC for stripping.
===========================================================
```


## trim  

```
===========================================================
Function Name: trim
-----------------------------------------------------------
Description:  Simple trim (POSIX compliant)
  to remove leading and trailing whitespace.
  Thanks to stackoverflow comment: 
  https://stackoverflow.com/questions/369758/how-to-trim-whitespace-from-a-bash-variable
-----------------------------------------------------------
Returns:  The input trimmed
-----------------------------------------------------------
Parameters:
===========================================================
```


## unregex  

```
===========================================================
Function Name: unregex
-----------------------------------------------------------
Description:  Escapes any special characters in given input
  Thanks to: http://stackoverflow.com/a/2705678/120999
-----------------------------------------------------------
Returns:  The input string with special characters escaped
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$string_input> 
 (1) Description: 
  The string to parse and escape.
===========================================================
```


## update_nano_functions  

```
===========================================================
Function Name: update_nano_functions
-----------------------------------------------------------
Description:  Update nano-shell to the latest version
  This will only succeed if no (or minimal)
  changes have been made to the script itself.
  nano-shell checks this by calculating an MD5SUM
  of the file (with certain variables excluded)
  and comparing it to the internal MD5SUM variable
  If they don't match, it will download the new
  version of nano-shell, but leave it alongside
  the old script with the same filename and
  the extension '.new' added to it.
-----------------------------------------------------------
Returns:  Status message indicating whether this was
  a success or the failure reason.
-----------------------------------------------------------
Parameters:
 (1) Parameter is OPTIONAL
 (1) Valid values:   <master,testing,bleeding> 
 (1) Description: 
  You can specify which branch to pull the
  release from. It defaults to 'master'
  but you can pull the 'testing' version
  or even 'bleeding' but this is not recommended
===========================================================
```


## wallet_balances  

```
===========================================================
Function Name: wallet_balances
-----------------------------------------------------------
Description:  Show all known pending and received balances on all accounts
  for given wallet UUID
  Returns JSON result directly from node, no parsing/formatting applied.
-----------------------------------------------------------
RPC call(s) used:  wallet_balances:wallet
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID to check
===========================================================
```


## wallet_change_seed  

```
===========================================================
Function Name: wallet_change_seed
-----------------------------------------------------------
Description:  Change the seed associated with the given wallet UUID
  into the given seed, sourced from a file.
  WARNING: Do not use this function on a shared server
  your seed could be exposed.
-----------------------------------------------------------
RPC call(s) used:  wallet_change_seed:wallet:seed
-----------------------------------------------------------
Returns:  JSON from the node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID you wish to associate with the seed
 (2) Parameter is MANDATORY
 (2) Valid values:   <$seed_file> 
 (2) Description: 
  The file containing your plaintext seed. The
  file should consist of a single line with
  your seed in plaintext.
===========================================================
```


## wallet_change_seed_text  

```
===========================================================
Function Name: wallet_change_seed_text
-----------------------------------------------------------
Description:  Change the seed associated with the given wallet UUID
  into the given seed.
  WARNING: Do not use this function on a shared server
  your seed could be exposed.
-----------------------------------------------------------
RPC call(s) used:  wallet_change_seed:wallet:seed
-----------------------------------------------------------
Returns:  JSON from the node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID you wish to associate with the seed
 (2) Parameter is MANDATORY
 (2) Valid values:   <$seed> 
 (2) Description: 
  The seed in plaintext. 
===========================================================
```


## wallet_contains  

```
===========================================================
Function Name: wallet_contains
-----------------------------------------------------------
Description:  Does this particular wallet UUID contain the given nano account
-----------------------------------------------------------
RPC call(s) used:  wallet_contains:wallet:account
-----------------------------------------------------------
Returns:  Boolean as number (1 true, 0 false)
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID to check for the given nano account
 (2) Parameter is MANDATORY
 (2) Valid values:   <$nano_address> 
 (2) Description: 
  The nano account address
===========================================================
```


## wallet_create  

```
===========================================================
Function Name: wallet_create
-----------------------------------------------------------
Description:  Creates a new random wallet
-----------------------------------------------------------
RPC call(s) used:  wallet_create
-----------------------------------------------------------
Returns:  Wallet UUID
-----------------------------------------------------------
Parameters:
===========================================================
```


## wallet_export  

```
===========================================================
Function Name: wallet_export
-----------------------------------------------------------
Description:  Returns a JSON representation of given wallet
-----------------------------------------------------------
RPC call(s) used:  wallet_export:wallet
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID to export
===========================================================
```


## wallet_frontiers  

```
===========================================================
Function Name: wallet_frontiers
-----------------------------------------------------------
Description:  Show all known frontier (head blocks) hash 
  paired with account numbers for given wallet UUID
  Returns JSON result directly from node, no parsing/formatting applied.
-----------------------------------------------------------
RPC call(s) used:  wallet_frontiers:wallet
-----------------------------------------------------------
Returns:  JSON from node RPC
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$wallet_uuid> 
 (1) Description: 
  The wallet UUID to check for frontier-account pairs
===========================================================
```


## work_peer_add  

```
===========================================================
Function Name: work_peer_add
-----------------------------------------------------------
Description:  Add a work peer to farm out the PoW
  operations on the node.
-----------------------------------------------------------
RPC call(s) used:  work_peer_add:address:port
-----------------------------------------------------------
Returns:  Text (success) or empty on failure.
-----------------------------------------------------------
Parameters:
 (1) Parameter is MANDATORY
 (1) Valid values:   <$work_peer_address> 
 (1) Description: 
  The work peer IP/host address
 (2) Parameter is MANDATORY
 (2) Valid values:   <$work_peer_port> 
 (2) Description: 
  The work peer port number
===========================================================
```


## work_peer_clear_all  

```
===========================================================
Function Name: work_peer_clear_all
-----------------------------------------------------------
Description:  Clear the list of all work peers 
  configured on the node.
-----------------------------------------------------------
RPC call(s) used:  work_peers_clear
-----------------------------------------------------------
Returns:  Text (success) or empty on failure.
-----------------------------------------------------------
Parameters:
===========================================================
```


## work_peer_list  

```
===========================================================
Function Name: work_peer_list
-----------------------------------------------------------
Description:  List all associated work peers. These
  are peers that help perform PoW operations
  (if configured)
-----------------------------------------------------------
RPC call(s) used:  work_peers
-----------------------------------------------------------
Returns:  JSON from the node RPC
-----------------------------------------------------------
Parameters:
===========================================================
```


