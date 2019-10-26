&raquo; [[Home]] &raquo; [[Payments]] &raquo; Player Guide

Payment groups are groups of characters you may use for automatic payment or taxation purposes.

# Creating a payment group
You can create a payment group with **/payment create [group]**. This will create a payment group with the given name.
You may then view information on it with **/payment info [group]**. This shows all fields of the payment group. As you will be owner of the group you just created, you may edit each field of the payment group, such as the amount, currency, and time between payments.
Payments will be made to and from the bank accounts of the characters in the payment group, so players should make sure their character has money in the correct currency.

# Depositing into a payment group
You can deposit money into a payment group using **/payment deposit [group] [amount]**. This will deposit money from your current character's bank account, in the currency set on the group, to the group. The money deposited into the group will be used for paying out to members of the group.

# Withdrawing money from a payment group
You can withdraw money from a payment group using **/payment withdraw [group] [amount]**. This will withdraw money from the group's balance, into your current character's bank account, in the currency set on the group. Please make sure the payment group has enough to make any outstanding payments if it pays out to characters, otherwise the payments will fail.

# Inviting characters to a payment group
As an owner of a payment group, you can invite someone to a payment group with **/payment invite [group] [player]**. This will send an invite to the player's active character, as long as they have played before and have an active character. If they are offline, they will be sent a notification upon joining the server again.

# Joining a payment group
If you have been invited to a payment group, you can join with **/payment join [group]**. This will send a notification to all owners telling them that you have joined, and make you eligible for future payments to/from the group.

# Kicking a member of a payment group
If you are an owner of a payment group, you can remove members using **/payment kick [group] [player]**. This will kick the player's active character. If you wish to remove another character, please get the player to switch character first. This will also remove any outstanding invites if the character has not joined.

# Leaving a payment group
You can leave a payment group with **/payment leave [group]**. This will make you ineligible for future payments unless reinvited, and send a notification to the payment group's owners.

# Removing a payment group
When a payment group has outlived its purpose, you may remove it with **/payment remove [group]**. This will remove the group and stop processing payments immediately.

# Modifying a payment group
As a payment group owner, you may modify the amount, currency, interval or name of a payment group with **/payment set [amount|currency|interval|name] [group]**. This will begin a conversation, where you may enter the value to set it to.
This may also be achieved with **/payment info [group]**.
When setting the amount, a positive amount will transfer from the payment group to the members, whereas a negative amount will transfer from the members to the group.