+++++++++++++++++++ start of consle output +++++++++++++++++++  
**noaml@noaml-laptop:**~/development/ruby/railroad$ git fetch  
>Warning: Permanently added the RSA host key for IP address '192.30.252.130' to the list of known hosts.  
remote: Counting objects: 22, done.  
remote: Compressing objects: 100% (11/11), done.  
remote: Total 22 (delta 11), reused 22 (delta 11), pack-reused 0  
Unpacking objects: 100% (22/22), done.  
From github.com:noless/railroad  
   bdb498b..cdb870f  noam_initial_site_app -> origin/noam_initial_site_app  

**noaml@noaml-laptop:**~/development/ruby/railroad$ git status  
>On branch noam_initial_site_app  
Your branch is behind 'origin/noam_initial_site_app' by 4 commits, and can be fast-forwarded.  
  (use "git pull" to update your local branch)
Changes not staged for commit:  
  (use "git add <file>..." to update what will be committed)  
  (use "git checkout -- <file>..." to discard changes in working directory)  
	modified:   app/controllers/articles_controller.rb
	modified:   app/views/articles/show.html.erb
	modified:   app/views/welcome/index.html.erb
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.project
no changes added to commit (use "git add" and/or "git commit -a")  
 
**noaml@noaml-laptop:**~/development/ruby/railroad$ git commit -a  
>[noam_initial_site_app bd09795] add remove to project  
 3 files changed, 18 insertions(+), 1 deletion(-)  

**noaml@noaml-laptop:**~/development/ruby/railroad$ git rebase  
>First, rewinding head to replay your work on top of it...  
Applying: add remove to project  
Using index info to reconstruct a base tree...  
M	app/controllers/articles_controller.rb  
M	app/views/articles/show.html.erb  
<stdin>:17: space before tab in indent.  
     		flash[:notice] = "NOT Successfully deleted message."  
warning: 1 line adds whitespace errors.  
Falling back to patching base and 3-way merge...  
Auto-merging app/views/articles/show.html.erb  
CONFLICT (content): Merge conflict in app/views/articles/show.html.erb  
Auto-merging app/controllers/articles_controller.rb  
Failed to merge in the changes. 
Patch failed at 0001 add remove to project  
The copy of the patch that failed is found in:  
   /home/noaml/development/ruby/railroad/.git/rebase-apply/patch  
When you have resolved this problem, run "git rebase --continue".  
If you prefer to skip this patch, run "git rebase --skip" instead.  
To check out the original branch and stop rebasing, run "git rebase --abort".  
 
+++++++++++++++++++ end of consle output +++++++++++++++++++ 

Merge conflict in app/views/articles/show.html.erb  
PROBLEM WITH:
    
    <p> 
      <strong>Title:</strong>
      <%= @article.title %>
    </p>
     
    <p>
      <strong>Text:</strong>
      <%= @article.text %>
    </p>
    
    <<<<<<< HEAD
    <p>
      <strong>Author:</strong>
      <%= @article.author %>
    </p>
    =======
    <button>
    <%= link_to "remove", article_path(@article), data: {confirm: 'Are you sure?'}, method: :delete %>
    </button>
    >>>>>>> add remove to project

after conflict resolve:

    <p>
      <strong>Title:</strong>
      <%= @article.title %>
    </p>
     
    <p>
      <strong>Text:</strong>
      <%= @article.text %>
    </p>
    
    <p>
      <strong>Author:</strong>
      <%= @article.author %>
    </p>
    
    <button>
    <%= link_to "remove", article_path(@article), data: {confirm: 'Are you sure?'}, method: :delete %>
    </button>

+++++++++++++++++++ start of consle output +++++++++++++++++++

**noaml@noaml-laptop:**~/development/ruby/railroad$ gedit app/views/articles/show.html.erb  
**noaml@noaml-laptop:**~/development/ruby/railroad$ git rebase --continue  
>app/views/articles/show.html.erb: needs merge  
You must edit all merge conflicts and then  
mark them as resolved using git add  

**noaml@noaml-laptop:**~/development/ruby/railroad$ git add app/views/articles/show.html.erb  
**noaml@noaml-laptop:**~/development/ruby/railroad$ git rebase --continue  
>Applying: add remove to project  

+++++++++++++++++++ end of consle output +++++++++++++++++++

#conflict resolved and pushed#
