1. How to create your public key:<br>
 `gpg --gen-key`<br>
After answer on several questions. If you made all right, public key will be created, but you need to save it. To do it type this command:<br>
`gpg --export -a "User Name" > public.key`<br>
That is all, public key with .key extension should appear in your folder.<br>


2. To encrypt some file, first of all, you need to have the public key of recipient.<br>
When you already got it, go to terminal and go to directory where file for encryption and public key of recipient are stored.<br>
Then you need to import puplic key:<br>
`gpg --import public.key`<br>
After it will show you ID of recipient.<br>
Then you can start encryption by using this command:<br>
`gpg -e file.txt`<br>
After system will ask you some questions, follow them. If you made all right, file with gpg extention will be stored in the same folder.<br>

3. How to decrypt encrypted file.<br>
Put this file to folder where your public key is stored and execute this command:<br>
`gpg -d file.txt.gpg`<br>
The system will ask your passphrase which you entered during public key creation.<br>
That is all! In terminal you will see decrypted message.<br>
