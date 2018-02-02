1. How to create your public key:</br>
 `gpg --gen-key`
After answer on several questions. If you made all right, public key will be created, but you need to save it. To do it type this command:
`gpg --export -a "User Name" > public.key`
That is all, public key with .key extension should appear in your folder.



2. To encrypt some file, first of all, you need to have the public key of recipient.
When you already got it, go to terminal and go to directory where file for encryption and public key of recipient are stored.
Then you need to import puplic key:
`gpg --import public.key`
After it will show you ID of recipient.
Then you can start encryption by using this command:
`gpg -e file.txt`
After system will ask you some questions, follow them. If you made all right, file with gpg extention will be stored in the same folder.


3. How to decrypt encrypted file.
1. Put this file to folder where your public key is stored and execute this command:
`gpg -d file.txt.gpg`
The system will ask your passphrase which you entered during public key creation.
That is all! In terminal you will see decrypted message.
