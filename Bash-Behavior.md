# What does bash do?

Your MAC probably starts your shell zsh. This project requires your shell to mimic as if it was in bash. There are minimal differences, but it's best to test in bash always to ensure you've done this properly. In order to have a bash shell instead of a zsh shell you will need to simply type "bash". Then you will see it will say "bash" as your prompt. *Keep in mind one portion of the project is displaying a prompt, may I recommend "minishell"* 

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

_Result, nothing will happen, note the bell next to the word "bash" in the window title has a bell next too it, showing that attempting to run cntrl-D is not possible_


