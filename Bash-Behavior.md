# What does bash do?

Your MAC probably starts your shell in zsh. This project requires your shell to mimic as if it was in bash. There are minimal differences, but it's best to test in bash always to ensure you've done this properly. In order to have a bash shell instead of a zsh shell you will need to simply type "bash". Then you will see it will say "bash" as your prompt. *Keep in mind one portion of the project is displaying a prompt, may I recommend "minishell"* 

<img width="150" alt="Screen Shot 2022-11-16 at 11 55 40 AM" src="https://user-images.githubusercontent.com/74955476/202163926-abd5593a-1f29-41aa-a562-acee52d0c3d5.png">

_Result shows the prompt change to say bash-3.2$_

## Simple Command & Global Variables (global variables not tested)

### Execute a simple command with an absolute path.

<img width="423" alt="Screen Shot 2022-11-16 at 12 08 26 PM" src="https://user-images.githubusercontent.com/74955476/202164918-4227ca88-7e3d-455e-a6fd-412d23a0556f.png">

### Test an empty command *press enter or "" or ''*

<img width="265" alt="Screen Shot 2022-11-16 at 12 10 54 PM" src="https://user-images.githubusercontent.com/74955476/202165453-a1ce9e72-c3d3-482e-95fd-dffb70d9bb25.png">

_Result of pressing enter_

<img width="234" alt="Screen Shot 2022-11-16 at 12 11 58 PM" src="https://user-images.githubusercontent.com/74955476/202165607-ed84b1bc-d93e-4a68-a20b-c0af31f10db8.png">

_Result of double quotes with nothing in between_

<img width="192" alt="Screen Shot 2022-11-16 at 12 14 01 PM" src="https://user-images.githubusercontent.com/74955476/202165977-fe2ce44e-450e-4b5c-841b-d2c416502d66.png">

_Result of double quotes with a space in between_

<img width="215" alt="Screen Shot 2022-11-16 at 12 15 31 PM" src="https://user-images.githubusercontent.com/74955476/202166266-979b584b-c9bd-47a0-9089-669582d04f3f.png">

_Result of single quotes with nothing in between_

<img width="204" alt="Screen Shot 2022-11-16 at 12 16 09 PM" src="https://user-images.githubusercontent.com/74955476/202166402-9a3eed53-f405-43fb-a252-ae626f8033b2.png">

_Result of single quotes with a space in between_

As you can see by pressing enter the prompt is simply returned, whereas by typing the quotes it does return a specific error message.

### Test only spaces or tabs

<img width="308" alt="Screen Shot 2022-11-16 at 12 20 58 PM" src="https://user-images.githubusercontent.com/74955476/202167339-fe7919d3-3a1c-4871-8326-906618cf8ca4.png">

_Result of a single tab_

<img width="128" alt="Screen Shot 2022-11-16 at 12 22 31 PM" src="https://user-images.githubusercontent.com/74955476/202167629-2e379362-b39a-427d-852f-8a6c5994537b.png">

_Result of a single space (and enter)_

As you can see with a tab there is a return to see all possible files, whereas the single (along with multiple) space(s) just returns a prompt.

**Please note if there is a "crash" you will fail and if something doesn't behave properly you will be given an "incomplete"**

## Arguments and History

### Execute a simple command with an absolute path with arguments but without single or double quotes

<img width="450" alt="Screen Shot 2022-11-16 at 1 38 02 PM" src="https://user-images.githubusercontent.com/74955476/202182698-6db22d04-9047-46c0-b56d-93b313d4b15c.png">

_Result is from the command ls in the directory of Downloads, showing the contents of the directory by file_

<img width="317" alt="Screen Shot 2022-11-16 at 1 46 41 PM" src="https://user-images.githubusercontent.com/74955476/202184425-bf4bfad2-5479-4512-8e3c-64714102c3ae.png">

_Result is from the command ls using the absolute path of /Users/cstaats/Desktop, the path is also the argument being given to ls_

<img width="353" alt="Screen Shot 2022-11-16 at 1 56 04 PM" src="https://user-images.githubusercontent.com/74955476/202186346-cd22176d-0f83-4ad5-ba6e-c833ed8a7b3f.png">

_Result from the command of "cat" using the absolute path of /Users/cstaats/Desktop/ with the argument of test.txt_

**Please note if there is a "crash" you will fail and if something doesn't behave properly you will be given an "incomplete"**

## Echo

### Execute the echo command with or without arguments, and with or without the _-n_ flag

<img width="118" alt="Screen Shot 2022-11-16 at 2 03 22 PM" src="https://user-images.githubusercontent.com/74955476/202187778-a903be40-434c-427f-b652-6e4cc37d18ed.png">

_Result of echo without an argument_

<img width="151" alt="Screen Shot 2022-11-16 at 2 02 31 PM" src="https://user-images.githubusercontent.com/74955476/202187602-d21c1b7e-93aa-4806-a23e-996f30601400.png">

_Result of echo with an argument of "hello"_

<img width="135" alt="Screen Shot 2022-11-16 at 2 04 05 PM" src="https://user-images.githubusercontent.com/74955476/202187879-1db11627-6f34-40de-bfca-b93e599b2e16.png">

_Result of echo with the -n flag but no argument_

<img width="174" alt="Screen Shot 2022-11-16 at 2 05 24 PM" src="https://user-images.githubusercontent.com/74955476/202188236-249dc439-cfd6-4f4d-9a5d-e4a5e4a4628c.png">

_Result of echo with the -n flag and argument of "hello"_

**Please note if there is a "crash" you will fail and if something doesn't behave properly you will be given an "incomplete"**

## Exit

### Execute exit command with or without arguments

<img width="117" alt="Screen Shot 2022-11-16 at 2 09 06 PM" src="https://user-images.githubusercontent.com/74955476/202188966-5af369e4-27e6-4a68-ac65-4531d083f0b8.png">

_Result of exit without any arguments (note the prompt)_

<img width="124" alt="Screen Shot 2022-11-16 at 2 12 27 PM" src="https://user-images.githubusercontent.com/74955476/202189780-2d74fe95-3ba5-475f-98f2-ffc316e6e543.png">

_Result of giving an argument of 2, running echo outside of bash (which has been exited) shows the last called exit code, which was 2_

**Please note if there is a "crash" you will fail and if something doesn't behave properly you will be given an "incomplete"**

## Return Value of a Process

### Execute a simple command with an absolute path or any other command with arguments but without single or double quotes. Then execute echo $?_

<img width="399" alt="Screen Shot 2022-11-16 at 2 17 38 PM" src="https://user-images.githubusercontent.com/74955476/202190881-755c91dd-8a25-4075-aec6-9d74192195a4.png">

_Result of running the two separate commands with absolute paths, and then echo for the error code, which is 0 because this was a success_

<img width="258" alt="Screen Shot 2022-11-16 at 2 21 35 PM" src="https://user-images.githubusercontent.com/74955476/202191693-0e839dbb-d780-4ed6-9f55-a3549b2fae96.png">

_Result when there was not a valid argument, where the echo $? command returns a 1, proving there is an error_

### Try expr $? + $?

<img width="168" alt="Screen Shot 2022-11-16 at 2 25 13 PM" src="https://user-images.githubusercontent.com/74955476/202192594-333a34bb-9604-44db-b588-a76eef1c0c06.png">

_Result shows 0 because the last call was successful (0) meaning 0 + 0 was used, which is 0_

<img width="262" alt="Screen Shot 2022-11-16 at 2 26 53 PM" src="https://user-images.githubusercontent.com/74955476/202192848-1ce8e47c-1d73-4b77-a872-3c3594f82dc0.png">

_Result is from a bash command that is not successful (1), meaning 1 + 1 was used, which is 2_

<img width="254" alt="Screen Shot 2022-11-16 at 2 29 24 PM" src="https://user-images.githubusercontent.com/74955476/202193437-944e6106-20c3-4a58-a0e0-a463f833ec92.png">

_Result from running a command that did not succeed, but then echo $? which does succeed means that the last error code is 0, not 1_

**Please note if there is a "crash" you will fail and if something doesn't behave properly you will be given an "incomplete"**

## Signals

### cntrl-C in an empty prompt

<img width="131" alt="Screen Shot 2022-11-16 at 2 39 29 PM" src="https://user-images.githubusercontent.com/74955476/202195621-17f5049f-3eef-4df9-92f3-232d800465cd.png">

_This is a visualization, as doing command and C does not appear in the shell_

<img width="114" alt="Screen Shot 2022-11-16 at 2 41 02 PM" src="https://user-images.githubusercontent.com/74955476/202196030-11e37f69-946d-432c-9ac4-ff9a885b3219.png">

_Result of command C, which displays a new line and a new prompt_

### cntrl-\

<img width="132" alt="Screen Shot 2022-11-16 at 2 42 36 PM" src="https://user-images.githubusercontent.com/74955476/202196351-b550900e-1aa7-40d1-86ee-b575aa536754.png">

_Result is that nothing will happen at all. The "\" will not appear on the command line at all._

### cntrl-D

<img width="160" alt="Screen Shot 2022-11-16 at 2 43 55 PM" src="https://user-images.githubusercontent.com/74955476/202196605-dad7e8b9-67aa-4a9a-ad67-8e989f0a7fef.png">

_Result is that the shell will revert to zsh, as the bash shell has been exited_

### cntrl-C after writing some things

<img width="223" alt="Screen Shot 2022-11-16 at 2 45 41 PM" src="https://user-images.githubusercontent.com/74955476/202197000-4e5c1af7-e076-4aa5-bd30-fe690d989ed3.png">

_Result is that the words that are typed on the command line do nothing, and a newline and new prompt are added (control C is done before you would have pressed the enter button)_

### Make sure the buffer is empty after the previous test by simply pressing "Enter"

<img width="193" alt="Screen Shot 2022-11-16 at 2 47 39 PM" src="https://user-images.githubusercontent.com/74955476/202197529-044a98a7-2a4b-4a71-a257-d07f193beb23.png">

_Result is an empty buffer, return is a newline, and new prompt_

### cntrl-D after you have written something

<img width="440" alt="Screen Shot 2022-11-16 at 2 50 29 PM" src="https://user-images.githubusercontent.com/74955476/202198186-ceae03a5-92a7-4fdd-8429-f885811ce2b5.png">

_Visualization of the shell before attempting this test_

<img width="512" alt="Screen Shot 2022-11-16 at 2 50 13 PM" src="https://user-images.githubusercontent.com/74955476/202198300-9e97277d-5522-4152-917e-5b94850c83b3.png">

_Result, nothing will happen, note the bell next to the word "bash" in the window title has a bell next to it, showing that attempting to run cntrl-D is not possible_

<img width="335" alt="Screen Shot 2022-11-16 at 2 54 56 PM" src="https://user-images.githubusercontent.com/74955476/202199152-f81a3e6f-2da4-47d7-b781-8eb92363d5fe.png">

_Result is that nothing happens at all, not even the bell at the window title appears_

### cntrl-C after running a command without arguments

<img width="123" alt="Screen Shot 2022-11-16 at 2 56 10 PM" src="https://user-images.githubusercontent.com/74955476/202199507-a6757f2f-13ee-4f11-a5e0-e39772cb82bd.png">

_Result is a visible command C, then a newline and new prompt_

### cntrl-\ after running a command without arguments

<img width="103" alt="Screen Shot 2022-11-16 at 2 57 31 PM" src="https://user-images.githubusercontent.com/74955476/202199815-15ba676e-c956-4eff-8724-86e293ae8da5.png">

_Result is a visible cntrl-\ and an error code, along with a newline and a new prompt_

### cntrl-D after running a command without arguments

<img width="166" alt="Screen Shot 2022-11-16 at 2 59 19 PM" src="https://user-images.githubusercontent.com/74955476/202200272-06208a06-0bdd-4244-a8ba-3f9d11dc9877.png">

_Result is that the hanging command is exited, but the bash shell is not exited (as it is when no command is given)_

**Please note if there is a "crash" you will fail and if something doesn't behave properly you will be given an "incomplete"**

## Double Quotes

### Execute a simple command with arguments and use double quotes (include whitespaces)

<img width="189" alt="Screen Shot 2022-11-16 at 3 02 58 PM" src="https://user-images.githubusercontent.com/74955476/202201001-431bcd0d-59dd-4a5a-9531-5830ef35d9da.png">

_Result is that the cat command ran with double quotes around the argument does show the contents of the file_

### Execute echo "cat test.txt" 

<img width="237" alt="Screen Shot 2022-11-16 at 3 04 21 PM" src="https://user-images.githubusercontent.com/74955476/202201475-dd6c82df-2b5a-4f28-92b5-246bf6fe4280.png">

_Returns the string within the double quotes, cat is considered a word, not a command, test.txt is also a word, not an argument_

**Please note if there is a "crash" you will fail and if something doesn't behave properly you will be given an "incomplete"**

## Single Quotes

### Execute a command with single quotes as empty arguments

<img width="209" alt="Screen Shot 2022-11-16 at 3 07 08 PM" src="https://user-images.githubusercontent.com/74955476/202202061-2d59713d-ae16-47b9-ad9a-822aee9ffdee.png">

_Result is as if there was not a single quote in the command line, there was an empty line, newline, then a new prompt_

<img width="233" alt="Screen Shot 2022-11-16 at 3 08 48 PM" src="https://user-images.githubusercontent.com/74955476/202202359-ae9c57de-3cab-4a36-a28f-9e97c3d79e8b.png">

_Result is that the cat command reads the single quotes without arguments as a wrong file/directory_

<img width="158" alt="Screen Shot 2022-11-16 at 3 10 30 PM" src="https://user-images.githubusercontent.com/74955476/202202741-9fab13b9-f581-4761-bc65-a7a9ba421146.png">

_Cat ran without arguments or single quotes hangs, ended with control C_

### Execute a command with single quotes and arguments within the quotes

<img width="201" alt="Screen Shot 2022-11-16 at 3 11 27 PM" src="https://user-images.githubusercontent.com/74955476/202203000-6a39a828-6858-4d1b-9cfb-9663ecefa09f.png">

_Returns the contents of the file, as it would without the single quotes_

### Execute using whitespaces, pipes, redirection, and environment variable

<img width="222" alt="Screen Shot 2022-11-16 at 3 12 54 PM" src="https://user-images.githubusercontent.com/74955476/202203310-edaae671-3d0e-47e9-be29-08e48ca10025.png">

_Returns the string within the single quotes, cat is considered a word, not a command, test.txt is also a word, not an argument_

<img width="217" alt="Screen Shot 2022-11-16 at 3 15 35 PM" src="https://user-images.githubusercontent.com/74955476/202203895-90226d20-68d9-4444-99ec-3f5a96c30bfb.png">

_Result is that whatever is within the single quote is treated as a string when using echo_

<img width="395" alt="Screen Shot 2022-11-16 at 3 16 50 PM" src="https://user-images.githubusercontent.com/74955476/202204249-612c95c5-3e0b-4ea7-b8af-052499c2a767.png">

_Result is as if there are no single quotes_

### Echo '$USER' 

<img width="206" alt="Screen Shot 2022-11-16 at 3 18 01 PM" src="https://user-images.githubusercontent.com/74955476/202204498-cd5a1cfb-2990-4679-bd21-99b2b088136e.png">

_Result is treated as a string, returns $USER_

## ENV

### type env in the command line

<img width="644" alt="Screen Shot 2022-11-16 at 3 21 42 PM" src="https://user-images.githubusercontent.com/74955476/202205419-bf043efa-64cf-4e66-9e7a-cff7051bf7c9.png">

_Result is the current environment variables_




## Redirection

### Execute commands with the redirections < and/or > 

<img width="249" alt="Screen Shot 2022-11-17 at 1 25 55 PM" src="https://user-images.githubusercontent.com/74955476/202445988-2a02bb37-24c1-42e0-b249-778ae44343f4.png">

_Result was that the redirection took the information within the file, and created the new file name that I had named "test1.txt". This is confirmed when I can the new file, it now exists, and has the same information as the original file._

<img width="258" alt="Screen Shot 2022-11-17 at 1 32 39 PM" src="https://user-images.githubusercontent.com/74955476/202447353-a73cb359-1e78-404e-8281-36a5fd66021d.png">

_Result when trying to redirect from a file that is the input and the output (same file). This will erase what is in the file and then return, but there is nothing so the prompt just returns._

<img width="338" alt="Screen Shot 2022-11-17 at 1 36 11 PM" src="https://user-images.githubusercontent.com/74955476/202448197-9218b798-ea99-4a50-bd9d-b4b00e2f993b.png">

_Result is that when redirecting from one file to another and back to the first file it will be blank, as it opens the output file first, which is also the input file, resulting in the input file being wiped again._

<img width="249" alt="Screen Shot 2022-11-17 at 1 39 58 PM" src="https://user-images.githubusercontent.com/74955476/202448939-08aa0fca-7941-4eb8-88bd-d8c987d69826.png">

_Result without the cat command is that the redirection still needs a command._

<img width="262" alt="Screen Shot 2022-11-17 at 1 41 25 PM" src="https://user-images.githubusercontent.com/74955476/202449226-393b2d29-d626-4951-9aad-611d05056f79.png">

_Result with the redirection in the opposite way is that it writes from the last file to the first/next file and then executes the command of cat_

<img width="265" alt="Screen Shot 2022-11-17 at 1 53 51 PM" src="https://user-images.githubusercontent.com/74955476/202451859-53b3f4fd-763d-4d38-84e7-c4639cfaeccd.png">

_Result of a << redirect, which opens heredoc. The input after the redirect is the end word. Heredoc opens and then you can type whatever you want for however long you want, but once you type the end "word" heredoc closes. Neither file is changed._

