Why not show an error code to the user, instead of some long string?  

|Code|Meaning|Files with this code|
|--|------|--|
|0x00010500|User is not allowed to go in here without the correct session being set.|[`/Include/OrderTicket/PayPalConfirmation.php`](https://github.com/HLPF/Website-2017/tree/master/Include/OrderTicket/PayPalConfirmation.php)|
|0x000D0001|User has somehow chosen a seat that is less than 0 or bigger than what the current seatmap can hold.|[`/Include/OrderTicket/ChooseSeat.php`](https://github.com/HLPF/Website-2017/tree/master/Include/OrderTicket/ChooseSeat.php)|
|0x000D0011|User was found in the member table, but no ticket was found in the database. Check prices and dates! This error is when a single ticket being bought.|[`/Include/OrderTicket/ChooseSeat.php`](https://github.com/HLPF/Website-2017/tree/master/Include/OrderTicket/ChooseSeat.php)|
|0x000D0012|User was not found in the member table and no ticket was found in the database. Check prices and dates! This error is when a single ticket being bought.|[`/Include/OrderTicket/ChooseSeat.php`](https://github.com/HLPF/Website-2017/tree/master/Include/OrderTicket/ChooseSeat.php)|
|0x000D0021|User was found in the member table, but no ticket was found in the database. Check prices and dates! This error is when multiple tickets are being bought.|[`/Include/OrderTicket/ChooseSeat.php`](https://github.com/HLPF/Website-2017/tree/master/Include/OrderTicket/ChooseSeat.php)|
|0x000D0022|User was not found in the member table and no ticket was found in the database. Check prices and dates! This error is when multiple tickets are being bought.|[`/Include/OrderTicket/ChooseSeat.php`](https://github.com/HLPF/Website-2017/tree/master/Include/OrderTicket/ChooseSeat.php)|