# Iteration 1

### Week 1 

### Meeting minutes: meeting 1, iteration 1 of 3

* Date: 09/16/2022 (Friday), 10AM, CST <br>
* In Attendance: Jeongwon Seo, Miao Miao, Junaid Hashmi <br>
* Target: Breakdown tasks and meet with Simin (staff supervisor) <br>
* Idea: Understanding what needs to be done by next Week   <br>
* Implementation: Set up Github repository and grant access as collaborators to stakeholders <br>
* Action Item: Complete setting up Wiki page on Github by tonight; responsibility Jeongwon <br>
* Action Item: Set up environments (solc, radare2) by the Week end; responsibility all team members <br>
* Action Item: Start implementation of translating input into bytecode before our next meeting (TBD); responsibility all team members <br>
* Total Meeting Time: 10AM – 12PM <br>
* Commit: None <br>

### Meeting minutes: meeting 2, iteration 1 of 3

* Date: 09/22/2022 (Thursday), 2PM, CST <br>
* In Attendance: Jeongwon Seo, Miao Miao, Junaid Hashmi, Simin Chen <br>
* Target: Review existing scripts, work_flow, and tasks to be done for improving scripts <br>
* Idea: Understanding overall tool environment and automation setup <br>
* Implementation: Setup copy of scripts on our machines, install python libraries, and test setup <br>
* Action Item: Obtain baseline scripts from Simin <br>
* Action Item: Install python libraries; responsibility all team members <br>
* Action Item: Test setup; responsibility all team members <br>
* Total Meeting Time: 2PM - 3PM <br>
* Commit: None <br>

***

### Week 2 

### Meeting minutes: meeting 1, iteration 1 of 3 

* Date: 09/23/2022 (Friday), 10AM, CST <br>
* In Attendance: Jeongwon Seo, Miao Miao, Junaid Hashmi, Dr. Wei Yang <br>
* Target: Sync up project progress with the stakeholder and set Week ly meeting schedules <br>
* Idea: Break down tasks for the following Week  <br>
* Action Item: Optimization Method and Display Error Message via pair programming; responsibility Miao <br>
* Action Item: Research Solc –help menu and implement script for parsing opcode and operands; responsibility Jeongwon <br>
* Action Item: Write a function to reformat bin and bin-runtime; responsibility Junaid <br>
* We plan on starting pair programming this upcoming Saturday (9/24/2022) <br>
* Total Meeting Time: 10AM - 12PM <br>
* Commit: None <br>

### Meeting minutes: meeting 2, iteration 1 of 3 

* Date: 09/25/2022 (Sunday), 5PM, CST 
* In Attendance: Jeongwon Seo, Miao Miao 
* Target: Set up Github Repository, discuss the implementation logic of the project, start pair programming to implement refactoring of the methods (prepare_data.py) 
* Idea: Build a starting foundation of the project 
* Implementation: Look through the required Python libraries and install them using PyCharm 
* Implementation: Start refactoring compile_source_project method to implement optimization via pair programming 
    * Pair Programming - Driver: Miao Miao, Observer: Jeongwon Seo & Junaid Hashmi
* Action Item: Start working on our individual tasks regarding the script 
* Total Meeting Time: 5PM-8PM 
* Commit:
    * [d0de5a855853325e40d5702631166bd234edaa24 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/d0de5a855853325e40d5702631166bd234edaa24)
    * [f2dd6c2acb1059b3c9c0097b8cbdc31597b9fcb4 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2dd6c2acb1059b3c9c0097b8cbdc31597b9fcb4)
    * [1a8093069c919fc1bf5332dff170edec4a0c0dae ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/1a8093069c919fc1bf5332dff170edec4a0c0dae)

### Meeting minutes: meeting 3 iteration 1 of 3 

* Date: 09/29/2022 (Thursday), 2PM, CST <br>
* In Attendance: Jeongwon Seo, Miao Miao, Junaid Hashmi, Simin Cheng <br>
* Target: Sync up project progress with the stakeholder and discuss tasks of the following Week  <br>
* Idea: Make sure the team is getting the tasks done on time and on schedule. Get approval from the stakeholder <br>
* Action Item: Make changes to error log --> produce CSV: input, output, error in logfile to show a quick status to the user; responsibility Miao <br>
* Action Item: Make changes to reformatting opcode --> use decomplile.py file as a dictionary when parsing through the generated opcode for formatting; responsibility Jeongwon <br>
* Action Item: Familiarize ourselves with scripts related to converting from binary code to opcode; responsibility all team members <br>
* Action Item: Read the additional documents provided by Simin regarding vectorization; responsibility all team members <br>
* Total Meeting Time: 2PM-3PM <br>
* Commit: None <br>

***

## Week 3 

### Meeting minutes: meeting 1, iteration 1 of 3 
* Date: 09/30/2022 (Friday), 10AM, CST <br>
* In Attendance: Jeongwon Seo, Miao Miao, Junaid Hashmi, Dr. Wei Yang <br>
* Target: Sync up project progress with the stakeholder and set Week ly meeting schedules <br>
* Idea: Break down tasks for the following Week  <br>
* Action Item: Optimization Method and Display Error Message via pair programming; responsibility Miao <br>
* Action Item: Research Solc –help menu and implement script for parsing opcode and operands; responsibility Jeongwon <br>
* Action Item: Raise issue on github/solidity for formatting opcode automatically --> However, the answers did not help and we decided to manually create a method of our own for the scope of this project <br>
* Action Item: Write a function to reformat bin and bin-runtime; responsibility Junaid <br>
* We plan on starting pair programming this upcoming Saturday (9/24/2022) <br>
* Total Meeting Time: 10AM - 12PM <br>
* Commit: None <br>

### Meeting minutes: meeting 2, iteration 1 of 3  
* Date: 10/01/2022 (Saturday), 2PM, CST <br>
* In Attendance: Jeongwon Seo, Miao Miao, Junaid Hashmi <br>
* Target: Pair programming to write a function to reformat bin and bin-runtime in utils.py file <br>
* Idea: Refactoring code for the project <br>
* Implementation: Modular function to reformat bin and bin-runtime in utils.py <br>
    * Pair Programming - Driver: Junaid Hashmi, Observer: Jeongwon Seo & Miao Miao <br>
* Action Item: Ask the stakeholder how to refactor the overall script in order to automate the hardcoded process of .bin to .bin.bin conversion using rax2; responsibility Junaid <br>
* Total Meeting Time: 2PM - 4PM <br>
* Commit: 
    * [341b3a999622b0dda328257434ca0b3ce99e31e9 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/341b3a999622b0dda328257434ca0b3ce99e31e9)
* Note: We will have a commit pushed as soon as we talk to our stakeholder regarding our issues and confusions

### Meeting minutes: meeting 3, iteration 1 of 3 
* Date: 10/06/2022 (Thursday), 2PM, CST <br>
* In Attendance: Jeongwon Seo, Miao Miao, Junaid Hashmi <br>
* Target: Pair programming to implement a function to reformat compiled .opcode files <br>
* Target: To sync up with each other and resolve any confusions regarding the reading materials and prepared questions to ask the stakeholder tomorrow (10/07/2022) <br>
* Idea: Refactoring code for the project <br>
* Action Item: Meet with the stakeholder tomorrow in class (10/07/2022 @ 12PM) to resolve any confusions <br>
* Action Item: break down tasks for the following Week  <br>
* Total Meeting Time: 2PM - 4PM <br>
* Commit: 
    * [1a15075ed8f759b4fc1574428174902910bd3621 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/1a15075ed8f759b4fc1574428174902910bd3621) <br>
    * [5bb95d64c1bcce256298a1096a8db045723124e1 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/5bb95d64c1bcce256298a1096a8db045723124e1) <br>
* Additional Commits to Merge PRs:
    * [de5289f75aec1a8fdffae87d3eb609205d6d2f12 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/de5289f75aec1a8fdffae87d3eb609205d6d2f12) <br>
    * [c9af22e021dde4bfda352728c254740b2a5d9d07 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/c9af22e021dde4bfda352728c254740b2a5d9d07) <br>

## Week 4

### Meeting minutes: meeting 1, iteration 1 of 3 
* Date: 10/07/2022 (Friday), 10AM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Simin Chen <br>
* Target: Meet Simin to address project questions and structure <br>
* Idea: Clarify coding structure and set next Week  goals <br>
* Action Item: Hold a meeting to set up all project related code files and their structure <br>
* Action Item:  Move current functions into Smart Contract Class <br>
* Action Item:  Start work on similarity comparison code <br>
* Total Meeting Time: 10AM - 12PM <br>
* Commit: None <br>
* Additional Commits to Merge PRs: 
    * [5ae1abd63d0ea4c8550e4e306634f54e83729ea6 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/5ae1abd63d0ea4c8550e4e306634f54e83729ea6) <br>

### Meeting minutes: meeting 2, iteration 1 of 3 
* Date: 10/08/2022 (Saturday), 2PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: To break down this Week 's tasks and re-establish Github repository <br>
* Idea: Sync-up with team members to ensure everyone understands current progress <br>
* Implementation: Re-establishing github repository on a new project structure discussed with Simin yesterday => Smart Contract and DB Classes
* Action Item:  Familiarize existing scripts and fully understand what a CFG is and its corresponding instructions. <br>
* Action Item:  Re-establish github repository on new project structure <br>
    * Junaid: 
        1. Check in Smart Contract and DB Class Skeleton file into repo
        2. Move.bin converter function into Smart Contract class
        3. Add a template config file into git repo <br>
    * Miao: 
        1. Move log functionality into Smart-Contract class <br>
    * Jeongwon: 
        1. Move assembly formatter code into Smart-Contract class <br>
* Action Item: Revisit Word2Vec, Doc2Vec, and ASM2Vec papers provided by Simin <br>
* Action Item: Go over train_model.py and learn gensim package features <br>
* Total Meeting Time: 2PM - 4PM <br>
* Commit: 
    * [382a37066e8dc94e7a5fb804f2032760be674866 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/382a37066e8dc94e7a5fb804f2032760be674866) <br>
    * [a1c3d8d52b59763ce0934167ae5eaab95148eb7e ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/a1c3d8d52b59763ce0934167ae5eaab95148eb7e) <br>
    * [fceb9d7a6ca8a5eb6d194c179ddb88291ced7c99 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/fceb9d7a6ca8a5eb6d194c179ddb88291ced7c99) <br>
    * [ccbb4d2dfd5d0ce81770dbe405f2959e34a71a05 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/ccbb4d2dfd5d0ce81770dbe405f2959e34a71a05) <br>
    * [5765ebfac63b2ef8a9f84c4131c5ae71c22c2653 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/5765ebfac63b2ef8a9f84c4131c5ae71c22c2653) <br>
    * [0a359c43db5b0d0be8f606299b821eab561d8cb7 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/0a359c43db5b0d0be8f606299b821eab561d8cb7) <br>
* Additional Commit to Merge PR:
    * [03772e4d8a48a6503e3664958f4f04d38c261d61 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/03772e4d8a48a6503e3664958f4f04d38c261d61) <br>

## Week 5

### Meeting minutes: meeting 1, iteration 1 of 3 
* Date: 10/14/2022 (Friday), 10AM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo, Dr. Wei Yang <br>
* Target: Meet with Dr. Yang to update our Week ly progress and receive feedback <br>
* Idea: Receive any feedback to make sure the project is moving in the right direction <br>
* Action Item: Wait for Simin's response to the questions we came up with regarding our understanding of the readings and concepts <br>
* Action Item: Wait for additional feedback regarding our newly refactored codebase <br>
* Action Item: Have an additional meeting in the afternoon to pair program the preliminary function of asm_2_vec <br>
* Total Meeting Time: 10AM - 11AM <br>
* Commit: None <br>

### Meeting minutes: meeting 2, iteration 1 of 3 
* Date: 10/14/2022 (Friday), 7PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: Implement asm_2_vec function <br>
* Idea: Start making progress on the implementation based on the newly reformed codebase <br>
* Implementation: Implement a preliminary asm_2_vec function and make sure it produces the correct set out output files <br>
    * Pair Programming - Driver: Miao Miao, Observer: Jeongwon Seo & Junaid Hashmi <br>
* Action Item: Hold another meeting on Sunday to:
    * Go over our understanding of the reading materials
    * Discuss and create Week ly tasks <br>
* Total Meeting Time: 7PM - 9PM <br>
* Commit: 
    * [cdaa70d9f5d79f0a8c52331ec457a95bb5671dec ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/cdaa70d9f5d79f0a8c52331ec457a95bb5671dec) <br>
* Additional Commit to Merge PR:
    * [87f6789159edebf3f8c86554e6d95a0297e1f6e1 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/87f6789159edebf3f8c86554e6d95a0297e1f6e1) <br>

### Meeting minutes: meeting 3, iteration 1 of 3 
* Date: 10/16/2022 (Sunday), 2PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: To break down this Week 's tasks <br>
* Idea: To set this Week 's goals to make good progress <br>
* Action Item: Review section 4.2 of the ASM2VEC paper to gain a better understanding of how the model is trained by Tuesday October 18, 2022<br>
* Action Item: Review test_model function by Tuesday October 18, 2022 <br>
    * Take a closer look at the compute_sim function and understand the functionalities <br>
    * Come up with any questions for further clarifications for Simin <br>
* Action Item: Review data processing functions by Tuesday October 18, 2022 <br>
    * Review to understand the functionalities of the make_dataset function <br>
    * Review to understand the functionalities of split_data function <br>
    * Come up with any questions for further clarifications for Simin <br>
* Action Item: Set up a new meeting time with Simin on Tuesday to ask the compiled questions and sync up for the past two meetings that were missed <br>
* Total Meeting Time: 2PM - 3PM <br>
* Commit: None <br>

### Meeting minutes: meeting 4, iteration 1 of 3 
* Date: 10/20/2022 (Thursday), 2PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: Pair programming to modify train_model and test_model functions in smart_contract.py and database.py files <br>
* Idea: To understand what the output of the values that represent the similarities of the inputs (testing data vs. training data) using the Doc2Vec model (gensim library) and how to implement one based on the concepts of asm2vec <br>
* Implementation: Training and testing Doc2Vec model using the gensim library <br>
    * Pair Programming - Driver: Jeongwon Seo, Observer: Junaid Hashmi & Miao Miao <br>
* Action Item: Meet with Simin or Dr. Yang tomorrow to raise concerns and ask questions to proceed to the next steps <br>
* Total Meeting Time: 2PM - 4PM <br>
* Commit: 
    * [57c73f3d24245778bc7359f499e9b8f61be94af8 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/57c73f3d24245778bc7359f499e9b8f61be94af8) <br>
* Additional Commit to Merge PR:
    * [5e1a01ad238da850858c3cfd3036e78b733e53ab ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/5e1a01ad238da850858c3cfd3036e78b733e53ab) <br>

## Week 6

### Meeting minutes: meeting 1, iteration 1 of 3 
* Date: 10/14/2022 (Friday), 10AM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo, Dr. Wei Yang <br>
* Target: Meet with Dr. Yang to update our Week ly progress and receive feedback <br>
* Idea: Receive any feedback to make sure the project is moving in the right direction <br>
* Action Item: Prepare demo for next class <br>
* Action Item: Meet with Simin (as soon as possible) to raise concerns and ask questions to proceed to the next steps <br>
* Total Meeting Time: 10AM - 12PM <br>
* Commit: None <br>

### Meeting minutes: meeting 2, iteration 1 of 3 
* Date: 10/23/2022 (Sunday), 2PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: Pair programming to: <br>
    * Refactor Doc2Vec Methods <br>
    * Move Opcode Files <br>
* Idea: To separate the two different methods to validate which model is better <br>
* Idea: To store the opcodes needed for the models in a separate directory for easier access <br>
* Implementation: Create a new script for DOC2VEC methods to separate from ASM2VEC methods (modularization) <br>
    * Pair Programming - Driver: Miao Miao, Observer: Jeongwon Seo & Junaid Hashmi
* Implementation: Move opcodes into a new directory to be used as inputs and save opcodes under the corresponding projects <br>
    * Pair Programming - Driver: Jeongwon Seo, Observer: Miao Miao & Junaid Hashmi
* Action Item: Research the differences between ASM2VEC vs. DOC2VEC and understand the architecture <br>
* Action Item: Implement ASM2VEC Library <br>
* Action Item: Test to evaluate whether this method works or not (feasibility) <br>
* Total Meeting Time: 2PM - 4PM <br>
* Commit: 
    * [a7bc8fcbea7df650c44777f5316c999a72f06d66 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/a7bc8fcbea7df650c44777f5316c999a72f06d66) <br>
    * [7c60b17ae8a04ffa4508d6ce42362fc4ae78e71a ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/7c60b17ae8a04ffa4508d6ce42362fc4ae78e71a) <br>
* Additional Commit to Merge PR:
    * [b1a3074e696edf498dd151248d32a9390ae355d4 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/b1a3074e696edf498dd151248d32a9390ae355d4) <br>
    * [6ebdb72bcb9ef2b2191d59c17591f59558678c04 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/6ebdb72bcb9ef2b2191d59c17591f59558678c04) <br>

### Meeting minutes: meeting 3, iteration 1 of 3 
* Date: 10/23/2022 (Sunday), 2PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: Pair programming to improve the accuracy of similarity results <br>
* Target: Prepare for the demo tomorrow and discuss future steps on how to make it even more accurate <br>
* Idea: Filter out empty opcode files to improve accuracy of the similarity results <br>
* Implementation: Create a static method remove_empty_files(dir_name) to filter <br>
    * Pair Programming - Driver: Miao Miao, Observer: Jeongwon Seo & Junaid Hashmi <br>
* Implementation: Test the results to validate by trying it with the optimized mode on and off <br>
* Action Item: Modify configurations of the code by setting a boolean value to determine which method it should take to evaluate the similarity value <br>
* Action Item: Use more examples to compare the similarities between the smart contracts <br>
    * Function-level comparisons from the generated opcodes <br>
    * Make minor changes to the source codes to validate whether our model is correct or not <br>
* Action Item: Set up a meeting time with Simin <br>
* Total Meeting Time: 2PM - 4PM <br>
* Commit: 
    * [d4571d7078b97d3638bf01a352ca08738aecbbfc ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/d4571d7078b97d3638bf01a352ca08738aecbbfc) <br>
* Additional Commit to Merge PR:
    * [912c20a250e005e9537fa3c6480d381673a57720 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/912c20a250e005e9537fa3c6480d381673a57720) <br>

# Iteration 2

## Week 7

### Meeting minutes: meeting 1, iteration 2 of 3 
* Date: 10/28/2022 (Friday), 10AM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo, Dr. Wei Yang <br>
* Target: Meet with Dr. Yang to update our Week ly progress and receive feedback <br>
* Idea: Receive any feedback to make sure the project is moving in the right direction <br>
* Idea: Give a demo to the class and receive feedback <br>
* Action Item: Compare between optimized vs. non-optimized versions of solc compiler <br>
* Action Item: Look into the source code itself more to understand why it was producing the wrong output <br>
* Total Meeting Time: 10AM - 12PM <br>
* Commit: None <br>

### Meeting minutes: meeting 2, iteration 2 of 3
* Date: 11/02/2022 (Wednesday), 7PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: Compare similarity statistics between DOC_2_VEC and ASM_2_VEC models <br>
* Idea: Implement similarity comparison using asm2vec model <br>
* Implementation: Integrate the preexisting algorithm of @oalieno [ASM_2_VEV](https://github.com/oalieno/asm2vec-pytorch) by using the functions provided by ASM_2_VEC pytorch library <br>
    * Pair Programming - Driver: Miao Miao, Observer: Jeongwon Seo & Junaid Hashmi <br>
* Action Item: Meet with Simin to update our progress and receive feedback <br>
* Total Meeting Time: 7PM - 8PM <br>
* Commit: 
    * [d3ce86e2d1af1e5e3430d3aca6bcda44cc18c01e ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/d3ce86e2d1af1e5e3430d3aca6bcda44cc18c01e) <br>
* Additional Commit to Merge PR:<br>
    * [7c089d30d064405e0842bbaf532196e6cba8eb98 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/7c089d30d064405e0842bbaf532196e6cba8eb98) <br>

### Meeting minutes: meeting 3, iteration 2 of 3
* Date: 11/03/2022 (Thursday), 2PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo, Simin Chen <br>
* Target: Update the stakeholder on our progress, receive feedback, and raise any concerns or questions that needed to be resolved <br>
* Idea: Receive any feedback to make sure the project is moving in the right direction <br>
* Idea: Understand what we have to do next Week  and break down tasks <br>
* Action Item: Fine-Grained version of calculating similarities <br>
    * Figure out why all opcodes are producing empty strings <br>
    * Implement creation of cfg using radare2 <br>
    * Test block-testing method to see whether that produces a better result <br>
* Total Meeting Time: 2PM - 4PM <br>
* Commit: None <br>

## Week 8

### Meeting minutes: meeting 1, iteration 2 of 3
* Date: 11/04/2022 (Friday), 4:30PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: Assign this Week 's tasks <br>
* Target: Start pair programming on the implementation of CFG using radare2 <br>
* Idea: Discuss what was talked about in class with Dr.Yang after giving a short demo <br>
* Idea: Give a demo to the class and receive feedback <br>
* Implementation: Implement creation of CFG in utils.py script using radare2 <br>
* Implementation: Output the opcode instructions based on different blocks instead of putting everything in one <br>
    * Pair Programming - Driver: Jeongwon Seo, Observer: Miao Miao & Junaid Hashmi <br>
* Action Item: Do more block-testing and compare the results <br>
* Total Meeting Time: 4:30PM - 7:00PM <br>
* Commit: 
    * [e77a99db33c387b03be800dbaea16d8cc0d9e7dc ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/e77a99db33c387b03be800dbaea16d8cc0d9e7dc) <br>
* Additional Commit to Merge PR: <br>
    * [2f726de15d2ec2e1c76ff253b5e63f801062afd1 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/2f726de15d2ec2e1c76ff253b5e63f801062afd1) <br>

### Meeting minutes: meeting 2, iteration 2 of 3
* Date: 11/06/2022 (Sunday), 8PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: Start second session of pair programming on reformatting ASM_2_Vec Implementation<br>
* Idea: Complete assigned task <br>
* Implementation: Change the flow of the ASM_2_VEC to compare block by block (block comparison/testing) <br>
* Implementation: Reorganize output directory structure
    * Pair Programming - Driver: Miao Miao, Observer: Jeongwon Seo & Junaid Hashmi <br> 
* Action Item: Prepare to show Simin and Dr. Yang on Thursday and Friday <br>
* Total Meeting Time: 8PM - 10PM <br>
* Commit:
    * [589f8a182d70266e47c2a768dff08f4339f7e7b1 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/589f8a182d70266e47c2a768dff08f4339f7e7b1) <br>
* Additional Commit to Merge PR:<br>
    * [b42bf9d7c457114333195d4ed12d7f7942122dd6 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/b42bf9d7c457114333195d4ed12d7f7942122dd6) <br>

### Meeting minutes: meeting 3, iteration 2 of 3
* Date: 11/09/2022 (Wednesday), 10PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo <br>
* Target: Start third session of pair programming on differentiating different contracts <br>
* Idea: Complete assigned task <br>
* Implementation: Look througha ll files in both white and blacklist directories and separate the good, bad, and the unknown contracts from "etherscan" <br>
    * Pair Programming - Driver: Junaid Hashmi, Observer: Jeongwon Seo & Miao Miao <br> 
* Total Meeting Time: 10PM - 12AM <br>
* Commit: None <br>

## Week 9

### Meeting minutes: meeting 1, iteration 2 of 3
* Date: 11/11/2022 (Friday), 10AM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo, Dr. Wei Yang <br>
* Target: Meet with Dr. Yang to update our Week ly progress and receive feedback <br>
* Idea: Receive any feedback to make sure the project is moving in the right direction <br>
* Action Item: Meet with Simin this Week end <br>
    * Discuss model training approach and ideas about tuning the model <br>
    * Hardware resources <br>
    * Does he have anything we can use as a starting point for model tuning? <br>
    * Discuss additional task from Prof. to compare two contracts for similarity <br>
    * Ask for explanations on key asm2vec model training concepts in the paper <br>
* Action Item: Compare statistics of optimization using a new dataset <br>
* Action Item: Discuss and prepare iteration-2 Presentation Demo next Friday (11/18/2022) <br>
* Total Meeting Time: 10AM - 12PM <br>
* Commit: None <br>

### Meeting minutes: meeting 2, iteration 2 of 3
* Date: 11/13/2022 (Sunday), 11AM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Simin Chen <br>
* Target: Meet with Simin to discuss any issues or problems we're facing <br>
* Idea: Receive any feedback to make sure the project is moving in the right direction <br>
* Implementation: Connect to the remote server that was set up by Simin <br>
* Action Item: Compare statistics of optimization using a new dataset provided by Simin <br>
* Action Item: Compare Statistics of Optimization Using a New Dataset <br>
    * Github Repository provided by Simin: https://github.com/PrCatch/etherscan-0815-0914 <br>
    * Download datasets and separate it into training (80%) to testing (20%) from etherscan repository <br>
    * For training and testing, compile them with optimized & non-optimized flags <br>
    * Train the model using the training dataset <br>
    * Given a block in optimized datset, find most similar in non-optimized dataset <br>
    * Compute similarity detection accuracy <br>
    * Also, compare the optimized vs non-optimized block (same block) to compute accuracy <br>
* Action Item: Discuss and prepare for the iteration 2 demo <br>
* Total Meeting Time: 11AM - 1PM <br>
* Commit: 
    * [e3138ead471bfc232b959da9f18b2914c8c3a4d7 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/e3138ead471bfc232b959da9f18b2914c8c3a4d7) <br>
* Additional Commit to Merge PR:<br>
    * [3336d17869a65f5f5cd07695d0f97a50be621ef4 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/3336d17869a65f5f5cd07695d0f97a50be621ef4) <br>

### Meeting minutes: meeting 3, iteration 2 of 3
* Date: 11/17/2022 (Thursday), 5PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo, Simin Chen <br>
* Target: Meet with Simin to update our Week ly progress and receive feedback <br>
* Idea: Receive any feedback to make sure the project is moving in the right direction <br>
* Implementation: Add contract-level comparison <br>
     * Pair programming: Driver - Miao Miao, Observers - Jeongwon Seo and Junaid Hashmi
* Implementation: Prepare powerpoint presentation for the iteration 2 demo <br>
* Action Item: Present iteration 2 demo and receive feedback from Dr. Yang <br>
* Total Meeting Time: 5PM - 7:30PM <br>
* Commit: 
    * [43bfd4cde4832fafa3cc7703d95529c322ff422e ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/43bfd4cde4832fafa3cc7703d95529c322ff422e) <br>
* Additional Commit to Merge PR:<br>
    * [6e025a7480618f5b915a205e5443a989033919de ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/6e025a7480618f5b915a205e5443a989033919de) <br>

# Iteration 3

## Week 10

### Meeting minutes: meeting 1, iteration 3 of 3
* Date: 11/18/2022 (Friday), 10AM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo, Dr. Wei Yang <br>
* Target: Meet with Dr. Yang to update our Week ly progress and receive feedback <br>
* Idea: Receive any feedback to make sure the project is moving in the right direction <br>
* Idea: Present the iteration 2 demo and receive feedback for next Week 's tasks <br>
* Action Item: Meet with Simin this Week end <br>
    * Research more about where the randomness is coming from (gensim API infer_vector) <br>
    * Figure out the threshold value to decide whether the contract is co-cloned or not <br>
    * A better way to filter out invalid asm_2_vec code <br>
* Action Item: Retrain the model using the modified version of the code <br>
    * Evaluate whether the similarity results have improved or not <br>
* Action Item: Discuss automation testing process <br>
* Action Item: Discuss code coverage library and its implementation <br>
* Total Meeting Time: 10AM - 12PM <br>
* Commit: None <br>

### Meeting minutes: meeting 2, iteration 3 of 3
* Date: 11/20/2022 (Sunday), 5PM, CST <br>
* In Attendance: Miao Miao, Junaid Hashmi, Jeongwon Seo, Simin Chen <br>
* Target: Meet with Simin to ask questions that were brought up after ITR-2 Demo and come up with a better approach to solve our issues <br>
* Idea: Receive any feedback to resolve issues <br>
* Idea: Brainstorm on implementing the probability density function and setting a threshold <br>
* Action Item: Retrain the model using the modified version of the code <br>
    * Evaluate whether the similarity results have improved or not <br>
* Action Item: Start implementation of the new approached discussed with Simin <br>
* Action Item: Discuss automation testing process <br>
* Action Item: Discuss code coverage library and its implementation <br>
* Total Meeting Time: 5PM - 7:45PM <br>
* Commit: None <br>

### Meeting minutes: meeting 3, iteration 3 of 3
* Date: 11/23/2022 (Wednesday), 3:30PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo <br>
* Target: Pair program on the new implementation approach discussed with Simin during the last meeting <br>
* Idea: Get improved set of results and have a more succinct flow throughout the code <br>
* Idea: Start working on the documentations needed for the final submission <br>
* Implementation: Modified format_opcode function <br>
* Implementation: Implement a new flow of comparing the similarity values using project-level and contract-level testing and produce a probability density function for both level testing to find the threshold of similarity values <br>
    * Pair Programming: Driver - Jeongwon Seo, Observer - Miao Miao
* Implementation: Implement revision of ASM2VEC model to follow the revised flow in DOC2VEC model <br>
    * Pair Programming: Driver - Miao Miao, Observer - Jeongwon Seo
* Action Item: Discuss automation testing process <br>
* Action Item: Discuss code coverage library and its implementation <br>
* Total Meeting Time: 3:30PM - 6:50PM <br>
* Commit:
    * [98147d6f9e12ecd4fbd89cff2743d6b32707ced5 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/98147d6f9e12ecd4fbd89cff2743d6b32707ced5) <br>
    * [44c27d324c5e455b70f8f340765aaa28d2a8ff09 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/44c27d324c5e455b70f8f340765aaa28d2a8ff09) <br>

## Week 11

### Meeting minutes: meeting 1, iteration 3 of 3
* Date: 11/26/2022 (Saturday), 5PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo <br>
* Target: Pair program on the new implementation approach discussed with Simin during the last meeting <br>
* Idea: Start working on the documentations needed for the final submission <br>
* Implementation: Add the distinguishing feature between co-cloned and non-co-cloned pairs of smart contracts based on the threshold computed by the probability density function graphs <br>
    * Pair Programming: Driver - Miao Miao, Observer - Jeongwon Seo
* Action Item: Improve DOC2VEC and ASM2VEC models <br>
    * Minor improvements on details <br>
* Total Meeting Time: 5PM - 6:30PM <br>
* Commit:
    * [2cc139072741ef13435a6ee7accaddbcf8c3f8f6 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/2cc139072741ef13435a6ee7accaddbcf8c3f8f6) <br>
* Additional Commit to Merge PR:<br>
    * [f35c2cf4fc8ceb3869fd96a41e0309b5fd616fd7 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f35c2cf4fc8ceb3869fd96a41e0309b5fd616fd7) <br>

### Meeting minutes: meeting 2, iteration 3 of 3
* Date: 11/27/2022 (Sunday), 3:30PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo <br>
* Target: Pair program on the action item decided on yesterday <br>
* Idea: Start working on the documentations needed for the final submission <br>
* Implementation: Improve Doc2Vec and Asm2Vec algorithms that were discussed in yesterday's meeting to fit the revised flows <br>
    * Pair Programming: Driver - Miao Miao, Observer - Jeongwon Seo
* Action Item: Improve DOC2VEC and ASM2VEC models <br>
    * Minor improvements on details <br>
* Total Meeting Time: 3:30PM - 4PM <br>
* Commit:
    * [e564539cc228c1436664db5f870c12ed05736cd8 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/e564539cc228c1436664db5f870c12ed05736cd8) <br>
* Additional Commit to Merge PR:<br>
    * [f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c) <br>

### Meeting minutes: meeting 3, iteration 3 of 3
* Date: 11/28/2022 (Monday), 8PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo <br>
* Target: Discuss the results gained from the PDF graphs and evaluate them together <br>
* Idea: Make sure the results validate our provings and estimations <br>
* Idea: Start on the final documentation deliverables <br>
* Action Item: Integrate unit testing onto the main project repository <br>
* Total Meeting Time: 8PM - 9:30PM <br>
* Commit: None <br>

### Meeting minutes: meeting 4, iteration 3 of 3
* Date: 11/29/2022 (Tuesday), 9:30PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo <br>
* Target: Work on the final documentation deliverables <br>
* Action Item: Integrate unit testing onto the main project repository <br>
* Total Meeting Time: 9:30PM - 11:30PM <br>
* Commit: None <br>

### Meeting minutes: meeting 5, iteration 3 of 3
* Date: 11/30/2022 (Wednesday), 7:30PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo, Junaid Hashmi <br>
* Target: Review unit testing and pair program on a few additional changes to the code <br>
* Idea: Start working on the documentations needed for the final submission <br>
* Idea: Wrap up unit testing for submission <br>
* Implementation: Integrate unit testing cases with the main source repository to see the test coverage report <br>
    * Pair Programming: Driver - Junaid Hashmi, Observer - Jeongwon Seo, Miao Miao <br>
* Implementation: Remove any redundant files or functions that are not used or not necessary <br>
* Action Item: Wrap up documentations for the final demo and deliverable <br>
* Total Meeting Time: 7:30PM - 11:30PM <br>
* Commit:
    * [ff2afdb7a91410423a590bd6203107e6e5b00a61 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c) <br>
    * [f62745ac36b5d16bec00047421a347a5523898b1 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c) <br>
    * [eafe9e909813b929823714ac9027dbb7a6c75c51 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c) <br>
    * [6375bbd1d38a306311146955199527ee4b70db67 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c) <br>
    * [1a6eaabc8731360b9f0cd722816990fc3b15fe22 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c) <br>
    * [eef2704b9edaed3034294e0274f98e6afeb9bd1a ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c) <br>
    * [456b5445aa0e08718bd03b1266999e5cd798d279 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/f2a459c151a90fd494a4cb57f01b8ecf9bb4ba0c) <br>
* Additional Commit to Merge PR:<br>
    * [4687f71584f71622b3b514ca21a851e247709e0a ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/4687f71584f71622b3b514ca21a851e247709e0a) <br>
    * [1419cf82b00a7869ce3c51c22e9b12ea623c479c ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/1419cf82b00a7869ce3c51c22e9b12ea623c479c) <br>
    * [c62af742b576bf942002817d7eb4eb823dbdd38f ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/c62af742b576bf942002817d7eb4eb823dbdd38f) <br>

### Meeting minutes: meeting 6-1, iteration 3 of 3
* Date: 12/01/2022 (Thursday), 2PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo, Junaid Hashmi, Simin Chen <br>
* Target: Review the overview of the project demo presentation and get feedback from Simin <br>
* Action Item: Implement any changes or suggestions provided by Simin <br>
* Action Item: Wrap up documentations for the final demo and deliverable <br>
* Total Meeting Time: 2PM - 3PM <br>
* Commit: None <br>

### Meeting minutes: meeting 6-2, iteration 3 of 3
* Date: 12/01/2022 (Thursday), 3PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo <br>
* Target:  Finish working on the documentations needed for the final submission <br>
* Idea: Implement any changes or suggestions provided by Simin <br>
* Action Item: Tag the final version of the code <br>
* Action Item: Set up Github Wiki and Repository for it to be submitted <br>
* Total Meeting Time: 3PM - 6:30PM <br>
* Commit: None <br>

### Meeting minutes: meeting 6-3, iteration 3 of 3
* Date: 12/01/2022 (Thursday), 8PM, CST <br>
* In Attendance: Miao Miao, Jeongwon Seo, Junaid Hashmi <br>
* Target: Modify the code and for the final tagged submission <br>
* Idea: Wrap up Github Wiki and Repository for it to be submitted <br>
* Idea: Wrap up documentation for final submission <br>
* Total Meeting Time: 8PM - 12AM <br>
* Commit: <br>
    * [fcbd4586c025a6cc721c77c2ab42ca86ffdc1336 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/fcbd4586c025a6cc721c77c2ab42ca86ffdc1336) <br>
    * [b34ca0d45d2dbef410fc9a4fba570256ef34242f](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/b34ca0d45d2dbef410fc9a4fba570256ef34242f) <br>
    * [e02694f8b0391f2dd5c611eb53ea9699f6fdd02e](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/e02694f8b0391f2dd5c611eb53ea9699f6fdd02e) <br>
    * [dce8fede0c98f078876cb13b297f6f26ca2e27bf](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/dce8fede0c98f078876cb13b297f6f26ca2e27bf) <br>
    * [58eae3d37d85a6780ab9afba175b67d12b54f990](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/58eae3d37d85a6780ab9afba175b67d12b54f990) <br>
    * [3e2e0c6c98850a4437ffa661e5227c91d1accd99](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/3e2e0c6c98850a4437ffa661e5227c91d1accd99) <br>
* Additional Commit to Merge PR: <br>
    * [ee4f5f3bc3ca37c6b62079baf1c8a2b419cab2f8 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/ee4f5f3bc3ca37c6b62079baf1c8a2b419cab2f8) <br>
    * [ad678f1666a9b0ef1d6ed3869b9368897ee39617 ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/ad678f1666a9b0ef1d6ed3869b9368897ee39617) <br>
    * [3154769083cb36f65ee759a554e74a8d3cbed73f ](https://github.com/mileyseo/Smart-Contract-Similarity-Detector/tree/3154769083cb36f65ee759a554e74a8d3cbed73f) <br>