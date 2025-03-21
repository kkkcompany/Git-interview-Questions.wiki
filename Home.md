Welcome to the Git-interview-Questions wiki!


1.* What is Version Control System?


Version Control System (VCS) is a tool that helps manage changes to source code over time. Here’s a breakdown of what it is and why it’s essential:

Purpose:
Tracking Changes: It keeps track of every modification to the code in a special kind of database. If a mistake is made, developers can turn back the clock and compare earlier versions of the code to help fix the mistake while minimizing disruption to all team members.

Collaboration: Multiple developers can work on the same project simultaneously without stepping on each other's toes. VCSs help manage simultaneous updates and ensure that the changes from different developers are combined seamlessly.

Types:
Local Version Control Systems: These are the simplest form of VCS. They involve keeping local copies of files that have changed. (Example: RCS)

Centralized Version Control Systems (CVCS): These have a single, centralized repository that all developers connect to. (Example: Subversion, CVS)

Distributed Version Control Systems (DVCS): Each developer's working copy of the codebase is also a repository that can contain the full history of all changes. (Example: Git, Mercurial)

Popular VCS:
Git: A distributed VCS that’s widely used. It allows for nonlinear development and is known for its flexibility and efficiency.

Subversion (SVN): A centralized VCS that has been popular for many years and is still in use in some projects.

Benefits:
Backup and Restore: All changes are stored in the VCS repository, providing a backup.

Synchronization: Helps synchronize code among different team members and maintain consistency.

Branching and Merging: VCSs support multiple branches, allowing developers to work on new features or fixes in isolation before merging them into the main codebase.

Traceability: Tracks who made specific changes to the code and why, helping in debugging and understanding the evolution of the project.

In a nutshell, a Version Control System is an essential tool for modern software development, ensuring that code is safely stored, easily shared, and efficiently managed.

2.* Why we need any Version Control System (v.C.S)
1. Track Changes Over Time
A VCS records changes made to files, so you can track who made what change and when. This history makes it easy to see the evolution of a project, helping you to understand why certain changes were made.
2. Collaboration
When multiple people are working on the same project, a VCS helps manage their contributions without conflict. Developers can work on different parts of the project simultaneously, and the VCS will merge changes or flag conflicts that need to be resolved.
3. Backup and Recovery
If something goes wrong or a mistake is made, a VCS allows you to roll back to an earlier, stable version. This means you won’t lose work, and it’s easier to recover from errors or bugs introduced by recent changes.
4. Branching and Merging
With a VCS, you can create separate branches to experiment with new features or fixes without affecting the main codebase. Once the new feature is ready, you can merge it back into the main branch. This supports parallel development and reduces risks when experimenting with new ideas.
5. Code Quality and Review
A VCS often supports code review processes, where team members can review each other's changes before they are integrated into the main codebase. This helps improve code quality and reduces errors.
6. Audit Trail
Every change in a VCS is recorded along with who made it, when, and why. This audit trail can be critical for understanding project decisions, troubleshooting issues, or meeting regulatory or legal compliance requirements.
7. Distributed Development (for tools like Git)
In distributed VCS like Git, each contributor has a full copy of the entire project history on their local machine. This makes it possible to work offline, and later sync the changes when you're back online. It also reduces dependency on a central server.
8. Collaboration Across Geographies
Developers can work from anywhere in the world, and VCS helps manage these remote contributions efficiently. It allows teams to work together seamlessly, even if they're located in different parts of the world.
9. Efficient Experimentation
You can experiment with new features or fixes in isolation, without disrupting the main project. If the experiment fails, you can easily discard the changes and go back to the stable version.
10. Improved Productivity
By organizing and managing the project efficiently, VCS reduces the risk of mistakes and redundant work. This allows teams to focus on delivering value and features faster.
Common VCS Tools:
Git: The most popular VCS today, especially for software development.
SVN (Subversion): An older, centralized version control system.
Mercurial: Another distributed version control system.

3.* What is the difference between SVN and Git?
<html>
<body>
<!--StartFragment-->
Feature             |          SVN                            |          Git

Type                | Centralized Version Control             | Distributed Version Control
Repository          | Single central repository               | Each user has their own full copy of the repo
Offline Work        | Requires network connection for commits | Fully supports offline work
Branching           | More cumbersome and slower              | Lightweight and fast branching
Performance         | Slower, especially for large projects   | Fast, local operations are quick
Storage             | Full copies of files stored             | Delta-based storage (efficient)
Conflict Resolution | Can be tricky and manual                | More automated and efficient
Popularity          | Legacy system, less popular now         | Industry standard, widely used

4.* Which VCS you prefer? SVN Or Git? Why?
Overall, Git offers a more modern, flexible, and powerful solution for version control, especially when collaborating in larger teams or on open-source projects. It handles large projects and complex workflows much better than SVN. While SVN can still be useful for smaller teams or projects where simplicity is key, Git is generally the preferred choice for most developers due to its efficiency, speed, and features that make managing complex, distributed workflows much easier.

5.* What are the advantages of Git over SVN?

6. Why we call Git as Distributed VCS?

7. Can you explain Git's End-to-End work flow?

8. How do you clone the code using git?

9.* What is the difference between Commit & Push?

10.* What is the difference bet'n Push and Pull?

11. Can you explain Git architecture?

12.* What is the diff. bet'n Centralized and Distributed VCS.

13. Have you ever created Remote repositories in Git? How?

14. What happens if I delete .git folder?

15. How do you configure username, email and editor first time 
    in Git?

16. Where Git stores configuration details?

17.* What is the advantage of STAGE in Git?

18. Git log options related questions
	--author
	--grep
	--oneline
	--since/until
	-n2

19. What is SHA-1? How Git uses this?

20.* I have a file modified in my Working directory. How do you 
    show the content diff?

21.* How do you show the content diff of a file which is staged?

22. How do you delete and rename a file in Git?

23.** What is your branching stratogy?
	Can you explain your release process/Stratogy?

24.** What branching model you suggest for parellel development?

25. Developer fixes a bug. How do you take the change to 
    production?

25.** Explain defferent branching models that you have worked-on.

26. Did you work on merging the code in Git?

27.* How do you merge the code in Git?

28.* What is merge? What is conflict?

29. When do we get conflict?

30.* What is fast-forward merge in Git?

31.* What is the difference between Merge and Rebase?

32.* How do you resolve the conflit in Git?

34.* What kind of conflicts you have seen?

35. Who resolves the conflicts?

36.** What is the difference between branch and tag?
	When do you create a branch and tag?

37. How do you create a branch and switch to that using single 
	command?

38. What is HEAD pointer in Git? Where Git store HEAD info.

39. Can we store binary files in Git?

40. Can skip the staging? How? what are the caveats?

41.* How do you list files/folders modified as part of a commit?

42.* How do you ignore: ex:
	all files ending with .class
	all files having alphanumeric
	all log files but not build.log

43. How do you add ignore list for all users?

44.* What are the different files you ignore in your project?

45. How to remove a committed change? Or can we remove?
		$ git reset --hard HEAD~1
		$ git reset --soft HEAD~1
46. How do you lock the branch

47. How do you clone the code from a particular SHA?

48. How do you restore a deleted file? Or previous changes of
	a file?

49. How do you list the diff. of a file between two different 
	branches.
		$ git diff dev_1.2.4...master -- LoginUser.java

50. How do you list the changes which are going to be fetched? 
method:1		
		$ git fetch		
		$ git log origin/master ^master
method:2
		$ git fetch && git diff master origin/master --name-only

51. What is Git Stash?

52. How do you add a new remote to git? Or How do you attach
	your local repo with remote?

53. What is git ls-tree?
	git ls-tree <sha> --> Lists files committed as part of 
	a commit.

54.How do you clone the repository with a single/particular branch?

$ git clone -b dev_1.2.4 --single-branch https://github.com/nageshvkn/flipkart899.git

55.
How to compare two branches?
$ git diff master..dev_1234 [compare local branches]
$ git diff origin/master..origin/dev_1234 [compare remote branches]


Qns:
1. How do you revert the code which is already committed in the repository?
2. User A has deleted the file in local repository. User B modified the same file and pushed to remote. Now, when user A push'es the file what will happen?
3. How do you make local repository as remote?
4. How do you push a new branch to remote repository?
5. How do you clone a single branch?
6. How do you search a commit based on time?
7. How do you clone a single folder / file? Or is it possible in Git?

7. How do you list the changes which are fetched?
	$ git diff origin/master
8. How do you list the changes before pull/fetch?
	$ git checkout master                                                  
	$ git fetch                                        
	$ git diff origin/master
	$ git remote rm origin
	$ git remote add origin https://github.com/nageshvkn/jinglegurus.git

9. Push a particular commit to remote repository
	$ git push origin 7d662c54a4e0367c:master

