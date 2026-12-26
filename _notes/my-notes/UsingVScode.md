---
title: IDE使用指南(以VScode为例)
---
# IDE使用指南(以VScode为例)
## 一、光标移动与文本删除
### 光标移动
为使说明清晰，特此规定VScode文本编辑器中行与段的定义，编辑器左侧的阿拉伯数字称为段号，段号所指示的段落，从段号所在行始，到下一段号所在行终（不包含下一段号的所在行），每一行则为可视化界面中文字展示的一行。Windows系统下的VSCode中，按下“Home”键，光标移动到所在行的行首，再次按下“Home”键移动到本段段首；按下“End”键，光标移动到所在行的行尾，再次按下“End”键移动到本段段尾。

每按下一次“←”或“→”方向键，光标按照箭头所示方向移动一个字符；
每按下一次“↑”或“↓”方向键，光标按照箭头所示方向移动一行，并在允许的情况下，保持列位置的不变，仅在光标位于一行末端，目标行字符长度短于当前所在行时，移动光标后，光标位于目标行的末端。
当光标所在行为最新行，或者说最底部的行时，仅按下“↓”方向键，效果与仅按一次“End”键效果一致，移动到本行末尾。

组合“Ctrl”键使用，效果则变为移动到当前编辑文本的开始和结尾处。
将“←”和“→”方向键组合“Ctrl”键使用，效果则变为每次按下，按照箭头方向移动一个词组的位置，英文中即为彼此间以空格隔开的单词，而中文的一行被视作一个整体，不以标点符号作分组，也就是说，其效果与仅按下“Home”或“End”一致。

在编辑页面按下快捷键Ctrl+G可以打开一个输入框，输入段号并回车即可将光标移动至输入段号段首处,在快速访问栏输入半角:也可使用该功能。
在通过任意方式移动光标位置后，都可以通过Ctrl+U快捷键回退一次光标移动。
### 文本删除
backspace和delete负责不同方向上的删除功能，仅按下backspace或delete时，则删除光标左侧或右侧的一个字符
backspace为左侧，delete为右侧，组合“Ctrl”键使用，则按前述方向以一个字符组为颗粒度进行删除。
## 二、段操作
### 创建新段
仅按下回车时在光标所在行的下方创建一个与本行缩进格式一致的新段，若光标所在行下仍有属于本段的行，则成为新段所包含的行，即按下回车，出现两个与回车相关的新段，分别是原段，包含光标所在行以下行的新段（若原段光标所在行之后为空白，则该段为空白段）；组合“Ctrl”键使用时，不打断光标所在段的内容，在下方新建一个空白段；组合“Ctrl+Shift”使用时，在光标所在行的上方创建一个与本段缩进格式一致的新段，即使光标所在行上方仍有本段包含的行，这些行并不会被归入新段。
### 段删除
按下快捷键“Ctrl+Shift+K”可以进行整段快捷删除，若此时选中的内容涉及多段，则所有段一并删除。若删除段落下方有不被删除的段落，则光标落至相邻的下方段落；若没有，则落至相邻的上方段落。
### 段剪切和段粘贴
在不选中文本的情况下，按下快捷键Ctrl+X会剪切掉包括回车键在内的所有本段内容，删除后的光标移动逻辑与段删除一致。选中文本的情况下，剪切内容则为选中内容，回车符位于一段的末尾，若标识选中内容的首尾光标未延伸至上一段或下一段，相应的回车符不会被选中。
在对文本进行粘贴时，粘贴内容出现在光标左侧。
### 段移动
若此时未选中文本，按下“Alt+↑/↓”，每次将光标所在段按箭头所示方向交换相邻段的位置，若选中文本，则选中文本涉及的所有段落被视为一段与其他段进行交换。
特别地，若段落被移至花括号内的代码块，则按照代码块缩进格式对移入段落进行缩进。
若再组合上“Shift”键，则可以将选中文本所涉及的所有段（若未选中文本，则默认光标所在段落），在光标所在段落的上方或下方（方向键决定）复制一次选中段落的所有内容，并将光标移至新生成的段落（若按↑则光标落至上方，若按↓，光标落至下方）。
### 符号间（章间）跳转
因为文件中一般以类、函数方法的定义组织具体代码，所以通过快捷键Ctrl+Shift+O展示当前文件所有类或函数的标识符，即可实现普通文章或小说中章节间跳跃的类似结果，在快速访问栏输入@符号亦可，在@符号后添加半角冒号:，即可对标识符进行分类，在不添加:的默认情况下，标识符按照文件从头到尾的顺序排列。
若要扩大标识符的搜索范围，可以使用快捷键Ctrl+T，将会在所有编辑文件中查找标识符，在快速搜索栏输入#符号亦可。
在符号后输入标识符并回车即可实现快速跳转。
### 快捷注释
按下Ctrl+/，VScode会根据当前文件语言自动注释光标所在段，再次按下取消注释。
## 三、辅助功能
### 快速补全
VScode中快速补全分有两种提示方式，分别是intelisense和inlinecompletion，前者是根据输入显示一个备选栏，后者则是根据输入在光标后以灰色显示可能的预期输入。
按下快捷键Ctrl+space可以强制调出intelisense，快捷键呼出忽视json中的定制化关闭，按下Esc则会关闭。
两种提示方式均通过按下Tab接受建议，intelisense为接收备选栏中被选中的方法，而inlinecomletion则为补全灰色方法。
### 方法简介
呼出intelisense的备选栏后，再次按下Ctrl+Space可以显示当前选中方法的一段简短功能介绍，按Esc关闭。
### 参数简介
在编辑传入方法的参数时，可以在方法括号内按下“Ctrl+Shift+Space”，显示一段展示该方法参数格式的帮助文字，按Esc关闭。
### 快速修复
VScode会检查出当前文件代码中可能存在错误和警告的部分，并提供修复建议，按“Ctrl+.”快捷键可以强制调出。
### Renaming（重构）
我们在编写代码的时候往往会出现需要修改已经声明的变量名或方法名，若通过搜索手动修改需要排除前缀相同而误识别的代码，并将正确识别到的逐一修改，重复又耗时，而Renaming功能帮助我们轻松实现修改变量名和方法名的需求，将光标移动到需要修改的标识符处，按下F2,重新输入修改后的标识符，VScode会帮助我们修改所有使用该方法或变量的代码。
除了批量修改调用代码，Renaming功能还能将选中的代码封装成指定类型的函数，只需要在按下F2前选中要封装的代码即可，随后输入的标识符则为新函数的标识符。
### 多光标
鼠标：长按Alt键，并使用鼠标左键点击想要增加光标的位置，即可生成一个新的光标，松开Alt再点击鼠标左键或按Esc后退出多光标状态。
键盘：按下快捷键“Alt+D”可以对选中的文本进行批量查找编辑，每按一次Alt+D都会在相同的文本处增加一个和选中文本与光标相对位置一致的新光标，注意，查找顺序是从文件头部向后查找的。
在选中多段的情况下，可以使用快捷键“Alt+Shift+i”批量在选中段落的末尾生成光标，每个段落一个光标。
### 鼠标悬停
鼠标悬停在变量或函数名上时会出现提示框，Ctrl键获取更详细的信息。
### 多文件跳转
#### 二个或三个同时编辑文件
这种情况下，与Windows的Alt+Tab切换窗口逻辑相同，使用快捷键Ctrl+Tab+（Shift）可以在当前编辑器打开的文件中跳转，当仅有两个正在编辑的文件时，不论是否组合按下Shift，都会将当前编辑页面转移至另一个编辑页面；当有三个正在编辑的文件时，不组合使用Shift，文件跳转仅会发生在当前编辑文件和上一编辑文件，组合使用Shift则会跳转到最近未被编辑过的文件（即除去当前编辑文件和上一编辑文件后剩下的文件）。
#### 更多数量的同时编辑文件
这种情况下建议使用快捷键Ctrl+P打开文件搜索框，输入具体文件的名称以打开编辑页面，所以在平时要规范命名文件名称以方便记忆。
在完整文件名（包括拓展名）后输入：number，按下回车，即可打开目标文件，并将光标移动至:后输入的数字对应的段号的段首。
### 方法声明、引用和实现快速跳转
在存在接口（interface）的编程语言文件中，鼠标悬停在方法名处，按下F12即可快速到达接口处的方法声明；按下Ctrl+F12即可快速跳转至方法的具体实现；按下Shift+F12将打开一个内嵌编辑器页面，显示所有对该方法的调用。
在不存在接口的文件中，F12效果总为跳转至实现处，无论是否组合Ctrl键使用。
### 自定义代码片段(snippet)
通过设置或快速访问栏，选择snippets功能，可以设置选定语言的代码块，每个代码片段具有一个名字（可以认为是比description更简短的代称），由三部分组成，分别是prefix（前缀，触发快速填充自定义代码片段的已输入前缀），body（主体，要填充的自定义代码片段）和description（描述，可选，用来叙述代码片段的功能等），以JSON格式展示，按照预定格式设置完成后，在编写选定语言的文件时，即可通过intelisence快速填充自定义代码块。

body的编写可以使用一些特定的语法以实现更复杂的功能。使用\$可以设置Tab stop，可以称为编辑点，\$后直接跟阿拉伯数字可以指定不同Tab stop的顺序，在插入body后鼠标光标会根据从小到大的顺序依次出现在不同位置的Tab stop，不同编辑点间使用tab进行跳转，可以设置多个阿拉伯数字相同的编辑点，在对其编辑时会自动创建多光标同时编辑。

除了直接跟阿拉伯数字，还可以在\$后跟一个花括号应用更复杂的语法规则，比如在编辑点预先插入占位符（placeholder），如\${1:placeholder}，编辑该位置时，占位符会被默认选中，除写死的字符串外，VScode还提供了与具体编辑状态相关的变量，如\$CurrentYears，\$TM_FILENAME。变量还允许通过正则运算对字符串进行修改以满足更复杂的需求。

也可以在编辑点对多个选项进行选择，语法格式为${1|option1,option2,...|}不同选项间用逗号隔开，|前的阿拉伯数字仍然表示编辑点序号。
## 四、Git
### Git下载与更新
首先，你需要先安装git，Windows系统下可以通过搜索Git官方网站下载可执行程序，也可以通过包管理软件（如scoop），通过命令行下载git。
下载完成git后，要设置本机Windows用户使用的代码提交用户名和网络邮箱。使用如下命令：

git config --global user.name "yourname"

git config --global user.email "youremail@example.com"

其中，参数global指明这些个人信息设置保存于用户git配置文件中，用于标识该用户对仓库的代码提交行为。
### init、add与commit
然后，我们在需要git管理的项目中通过终端命令初始化一个本地仓库，在这里以VScode为例，使用VScode打开项目文件夹，使用快捷键Ctrl+`（Esc下的按键）打开VScode内的终端，输入以下命令：

git init

其中，init即initialize的前缀。
之后我们就创建了一个追踪该项目文件变化的git，在该项目文件夹中可以看到一个git文件夹（Windows系统中默认隐藏，需勾选“显示隐藏文件夹”）。

在仅涉及本地仓库时，git由三部分组成，分别是workspace（即我们编辑的本地文件），stage（暂存区，临时存储更改的文件）和respository（本地仓库，保存了我们每次提交的修改以及相关用于作者标记的信息，）。

每次提交（commit）都需要我们先将修改的文件添加到缓存区，使用命令：

git add FilePath

其中FilePath使用相对路径，相对路径的一些简略写法也被git所接收，如添加当前文件夹中的所有文件，使用命令：
git add ./*

再使用如下命令，将stage中的文件commit至repository：
git commit -m "info about this commit"

-m参数要求在其后增加本次commit的必要信息
我们可以使用如下命令查看当前项目的提交记录，在需要时，根据message确定要回退版本的哈希值。
### 借助log与reflog通过revert和reset自由调整repository版本
git log

该命令会以当前commit为基准，显示前几次的commit，一旦repository中发生过回退，基准就会变为回退的commit，举例来说，假设自repository初始化后一共发生过5次commit，为了方便指代，按先后顺序标记五次commit分别为第1，2，3，4，5次commit，若此时repository回退到第3次commit，这时再使用git log命令，只会显示第1，2，3次commit，而无法看到第4，5次commit的记录。

git log还可以增加参数--oneline省略某些内容，让每条commit以一行的形式输出hash和message。--graph会通过ASCII字符绘图展示提交情况，从上到下展示从晚到早的commit，--all显示包括远程分支在内的所有分支。

在常输入一些长度较长的命令时，可以打开项目的.git文件夹编辑config文件，在其中可以使用[alias]来自定义命令别名，按如下格式：

graph = log --all --oneline --graph

\<alias> = \<string of command>

如此使用命令 git graph即可快速绘制commit历史图。

根据哈希值（输入能唯一确定commit记录的哈希值前缀，git会根据前缀搜索确定commit记录）回退respository中存储的项目文件，且回退后，发生在当前commit之后的commit历史会丢失，使用如下命令：

git reset -hard HashId

其中参数-hard表示本次回退会覆盖掉本地文件，即将workspace中的项目文件一并回退。
也可以根据commit时间线回退，如下述命令：

git reset -hard head^

其中head表示repository中当前的文件版本，每增加一个\^表示向以前再回退一个版本，为避免\^数量过多影响输入效率，也可以通过下述命令实现根据与当前repository版本的相对“距离”回退repository：

git reset -hard head~number

其中number为阿拉伯数字，对应上一条命令中^的数目，注意，number取1时表示当前版本的上一个版本而不是当前版本。
当我们已经回退到一个更旧的版本后，又需要回退到一个相对这个更旧版本更新的版本，这时就不能通过git log得到hashid来回退，我们可以使用命令

git reflog

该命令获取ref变动的日志，其中不仅会包含reset的回退记录，也会包括回退前最新的commit记录，我们就可以根据reflog中相关commit的hashid再使用命令 git reset -hard hashid恢复repository。
git reset命令一般仅在出现大量不该提交commit的情况下使用，因为其会破坏commit时间线，删除reset所在commit记录之后所有的commit记录，在连接远程仓库的情况下，使用reset会使本地repository的版本落后于远程仓库，推送时会被终止，若你与他人协作，请沟通后再使用强制推送，以免不必要的内容丢失。仅单次commit想要取消时建议使用命令

git revert \<commit-hash>

其仅会增加一条revert commit，并将哈希值指定的commit中的修改回退，不删除commit记录，若已连接远程仓库，再次使用git push命令即可推送本次revert。
### 借助status调整stage与workdirectory
使用git status命令根据当前状态的不同提示用户将修改add到stage或将stage中的修改commit到repository，并会给出实现用户预期的命令格式。

当workdirectory中有修改未add到stage中时，使用git status会提示使用git add命令将修改添加到stage中，或使用git restore命令后跟文件相对路径，将workdirectory中未add的修改删除。

在根据上述建议令workdirectory与stage中的修改记录保持一致，即没有相对于当前版本的repository除stage内保存修改以外的修改时，再次使用git status命令，会提示用户使用git commit命令将stage中的修改提交至repository中；或使用git reset head filename，将stage中保存的修改记录清除，此时head没有添加^或~参数，即指repository的当前版本，也可以使用命令 git restore --staged filename将stage中的修改记录删除。

还可以使用 git restore --staged --worktree \<filename>将stage和workdirectory中不同于当前repository的修改一并删除。

### 删除文件和文件夹(取消追踪)
删除文件不同于修改，误删时往往会造成重大损失，因此删除后有多种方法恢复。当我们在workdirectory中删除被git追踪（tracked）的文件时，使用git status命令会提示有文件被删除，若我们确定要删除该文件，需先将改动add到stage中，并使用commit提交至repository。

使用命令git rm filename可以快捷地将文件从workdirectory中删除，并将记录add进stage中；若误操作导致workdirectory中文件被删除，可以使用前一小节内所述内容，使用git restore filename恢复被删除的文件；若使用了git rm命令，可以先清空stage的改动，再恢复workdirectory；也可以通过git restore --staged --worktree filename同时清空缓存区和工作区的删除。

在删除文件夹时，我们可以添加参数-r(recursive,递归)，删除该文件夹内的所有内容，包括其中的子文件夹。如果我们希望仅仅取消git对文件的追踪，已经将相关文件添加进.gitignore中，则可以添加参数--cache，这将会保留文件在本地工作目录中，仅取消对该文件的追踪，并且由于.gitignore中的规则，取消追踪后也不会在该文件处标识未追踪。
### 分支创建与管理
未创建新分支的情况下，git使用HEAD和master分别追踪当前分支和当前提交。
使用命令git branch \<name\>可以创建新分支，并以你输入的name命名，这时你可以通过命令
git switch \<name\>将工作区切换到由你输入的name指定的分支，之后的commit将由你指定的分支进行追踪，而master仍然指向你在master分支最新的提交。

使用命令git branch可以查看现有分支以及当前所在的分支（分支名前有一星号*标识）。

使用命令git branch -d \<name\>可以删除由你输入的name指定的分支。

使用命令git switch -c \<name\>可以快捷完成分支创建和切换，新分支名称由你输入的name确定。

使用命令git branch -m \<new-name>可以将当前分支名字更改为指定的new-name，也可以再增加一个参数，变为git branch -m \<old-name> \<new-name>，将old-name指定的分支名更改为指定的new-name。该命令仅修改本地分支名称，若旧分支已推送到远程仓库，则需要先使用命令

git push origin --delete \<old-name>

删除原有分支，再使用命令

git push origin \<new-name>

推送新命名的分支。

更改分支名后还需要在新分支重新使用如下命令重新确定与远程新分支的上游关系。

git branch -u orign/\<new-name>

使用如下命令删除本地fetch的旧远程仓库分支

git fetch --prune

使用命令`git push -u <remote_repository> <remote/branch>`可以将当前分支推送到远程仓库<remote_repository>，并命名为<remote/branch>

使用命令`git push --delete <remote_repository> <remote/branch>`可以删除远程仓库<remote_repository>的分支<remote/branch>

### 分支合并
在多人协作开发同一个远程仓库时，我们常会遇到需要合并不同人开发工作的情况，在所有开发人员从远程仓库拉取到当时最新的仓库文件后，有人率先提交了自己所增加的代码，其他人此时再想提交自己的代码，就会因为版本落后于远程仓库而无法提交，此时就需要重新拉取最新版本的远程仓库，并将其与本地仓库的内容合并，此时就需要使用命令`git merge [source_branch]`，将由你输入的source_branch所指定的分支与你当前所在分支进行合并，远程仓库需要需要通过[alias/branch]的形式同时指定仓库名与分支名。若不输入参数，仅使用git merge命令，则与当前追踪的远程分支进行合并。

此时有两种情况，合并的分支中，一个分支的提交记录是另一个分支提交记录的子集，则当前所在分支的指针直接指向两个分支中最新的提交记录，这种合并方式称为fast-forward（快进）。合并后两条分支的commit记录和仓库内容都会保持一致。

另一种情况是，两条分支各自存在独有的commit记录，这时，git会确定两个分支的共同祖先，即两条分支产生提交记录分歧前最新的提交记录，给目标分支创建一条包含合并源分支更改内容的commit记录，源分支仍然指向旧提交记录，而目标分支将指向新生成的合并commit。这种合并方式称为recursive（递归）或3-way merge三方合并。

如果我们想强制使用3-way merge，我们可以使用

git merge --no-ff \<sourcebranch\> -m

其中--no表示禁止，-ff即fast forward，删去--no参数，本次merge则使用ff方式，由于使用三方合并需要创建一条新的commit，所以需要增加-m参数并附上commit信息，否则会进入vim编辑器要求补充commit message。

使用命令git log即可查看当前分支指针指向快照前几次的commit记录。

以上讨论仅为使用merge合并后commit记录的变化，至于合并时代码的变动，在没有安排合理的组织和沟通方式时，常常会产生conflict（冲突），即不同分支对同一处代码进行了不同的修改，这时我们就需要对所在分支进行新的commit以消除冲突，完成合并。
### 撤销合并
如果在分支合并后出现了合并冲突的情况想要回到合并前的状态，撤销所有未提交的更改，可以使用命令git merge --abort（tip:git命令中缩写使用-前导符，参数全称使用--前导符），如果此时部分合并内容已经提交甚至推送，请回退本地repository版本并强制覆盖远程repository。

如果想要保留合并后未冲突的部分，仅放弃发生合并冲突的更改，可以使用git reset --merge，其会将HEAD重置回上一次提交所在的位置，并保留合并分支未发生冲突的合并内容。
### 临时存储
由于stage和workdirectory的修改是基于现有分支的，所以若此时有未被commit的修改，是无法切换分支的。但实际生产环境中常常需要临时再创建一个分支，将原工作分支的内容暂存起来，这时就需要如下命令

git stash push [-u] [-a] -m

其中可选参数-u表示保存当前未被追踪的文件，-a表示保存所有文件，包括被列入.gitignore中的文件，-m参数与前述命令中该参数的功能一致，用于添加辅助信息。

我们可以创建多个stash，使用命令

git stash list

即可查看当前存储的stash有哪些，并且会给出每个stash的编号，保存时所在的分支名，注释信息。
使用git stash apply即可恢复当前分支保存的stash，若有多个可通过命令
git stash apply stash@{number}
指定stash恢复，其中number是git给每个stash的编号，通过命令git stash list可以查看。
git stash apply不会删除存储的stash，使用命令git stash drop可以删除当前分支保存的stash，同样使用如下命令

git stash drop stash@{number}

可以删除指定stash。

而使用命令git stash pop可以快速恢复并删除最新的stash记录，添加参数stash@{number}可以恢复并删除指定stash。
### 移植commit
当我们想要将其他分支的某个commit应用到当前分支时，我们可以通过以下命令实现：

git cherry-pick \<commit-hash\>

该命令会在当前分支应用一次由你输入的commit-hash指定的提交。该commit-hash为commit所在分支被记录的哈希值。只要输入能唯一确定commit的哈希值前缀即可，不用全部输入。
### 标签tag
不同于总指向分支最新commit的指针Master和当前分支最新commit的指针HEAD，标签tag指向固定的某次commit，标签名则用来添加一些帮助项目管理的注释性文字，实际使用中常以版本号，如v1.0等来命名。

使用如下默认命令，可以对当前分支最新commit打上标签：

git tag \<name> [commit-hash]

添加参数[commit-hash]可以指定commit打标签name。

git tag可以查看当前分支中commit被打上的标签，想要额外增加注释文字，可以使用如下命令：

git tag -a \<name> -m \<message>

其中参数-a（annotated）意为保存标签者的相关信息并提供校验方式，参数-m后message为标签的注释信息。其中，不增加-a/m参数的标签称为轻量标签，仅为一个有名字的固定指针，增加相关参数的称为注释标签，对打标签行为的相关信息进行专门存储。

想要查看包括注释在内的进一步信息，可以使用命令：

git show \<tag-name>

即可查看被打上指定名字标签的commit的信息，以及标签的注释信息message。

推送时默认不推送标签，可以使用如下命令进行推送：

git push --tags

该命令会向设置地上游推送本地repository上所有远程仓库没有的tag，也可以使用如下命令

git push origin \<tag-name>

指定推送特定标签。

如果我们想要删除标签，且标签仅存在于本地的时候，我们可以使用如下命令快捷删除：

git tag -d \<tag-name>

即可删除指定标签，如果标签已不幸推送到远程仓库，则需要使用如下命令做一次特殊的push

git push origin --delete \<tag=name>

使用命令git ls-remote --tag origin可以查看当前fetch版本远程仓库的tag信息。
### .gitignore
在仓库根目录中添加.gitignore文件可以让git不再追踪某些文件或追踪某些文件。Github上有各个领域开发时.gitignore文件的模板，仓库地址为https://github.com/github/gitignore。

当我们add某些文件时，发现某些应该被add的文件被.gitignore中的规则拦截，我们可以使用命令

git check-ignore -v \<file-name>

确定文件中哪行的规则对file-name指定的文件生效了，即可快速进行定位。
若立即add的需求比较迫切，可以在add命令中添加-f参数强行添加。

在.gitignore文件中，想要放行（跟踪）特定的文件，可以使用如下形式

!\<file-name>或

!\<folder-name>\\

注意file-name中包含该文件的后缀名。文件.gitignore中的规则使用正则表达式语法书写，如果我们想要让git忽视文件，只需要输入文件名称(包括拓展名)的正则表达式，若我们想让git忽视文件夹及其内的所有内容，则需要在名称后添加\，表示这是一个目录的名称。
### .config
git根据应用范围可以将配置分为仓库级、用户级和系统级，应用范围从小到大，优先级从高到低。
配置文件中一般以[function]区分不同方面的配置，例如[alias]用于个性化配置命令别名，提高命令输入效率。

Windows系统下，仓库级配置文件.config存储在初始化后的仓库隐藏文件夹.git中，打开后即可更改配置文件，也可通过命令行对其进行编辑。

使用命令git config list --local可以在命令行查看仓库配置文件；使用命令git config list --global可以在命令行查看用户配置文件;使用命令git config list --system可以在命令行查看系统配置文件。

### 移除本地仓库

确认不再使用git管理本地工作目录后，删除工作目录中的`.git`文件夹即可。值得注意到是，在VScode中的终端执行删除命令可能无法删除，需要在系统终端中尝试重新删除。通过`git status`命令即可验证本地仓库是否删除。

### 远程仓库（以GitHub为例）

#### 建立连接

在添加远程仓库前，首先要确定与Github服务器的远程连接方式，以SSH连接为例，首先我们需要在自己的电脑上建立用于SSH连接的密钥，通过命令
ssh-keygen -t ed25519 -C "your_email@example.com"
可以生成用于SSH连接的密钥和公钥，其中以后缀名.pub结尾的文件为公钥文件，用于在连接时交换，私钥文件用于在本地验证身份，一定不能公开，在上述命令中，-t参数后的ed25519指定了密钥加密方式，-C参数后的message用于设定密钥中的相关个人信息。

生成密钥后，来到GitHub页面，点击个人头像，选择settings，进一步点击SSH and GPG keys选项，在新页面中点击SSH keys旁边的New SSH key按键，自己取定SSH key的title，默认令牌类型，使用文本编辑器打开公钥.pub文件，将其中所有内容（包括不同参数间的空格）复制到下方的文本框中，点击Add SSH key。

在账户上添加完成我们设备的SSH公钥后，就可以测试与GitHub的连通性，打开终端，输入以下命令：

ssh -T git@github.com

其中，-T参数表示在本次连接中禁用伪终端，适用于仅测试连接。

一般在首次连接时，会弹出以下警告

The authenticity of host 'github.com (xx.xx.xx.xx)' can't be established.

RSA key fingerprint is xx.xx.xx.xx.xx.

Are you sure you want to continue connecting (yes/no)?

该警告用于提示用户确认本次连接RSA key的fingerprint是否属于Github服务器，而Github的RSA key fingership为uNiVztksCsDhcc0u9e8BujQXVUpKZIDTMczCvj3tD2s

Ed25519的key fingership为+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU

在确定与警告所给fingership一致后，输入yes，一般就会弹出连接成功的提示。
之后我们需要确定远程仓库与本地仓库的对应关系。根据Github上创建新仓库后的提示，我们选择推送已经存在的repository，输入以下命令：

git remote add origin git@github.com:yourusername/remoterepository.git

其中origin是对后续远程仓库的再命名，用于避免每次输入重复的远程仓库名称。无提示则说明远程仓库连接成功。使用命令git remote -v即可查看当前与repository建立连接的远程仓库。

git branch -M master

该命令则是在本地仓库强制创建名为master的分支，成功创建后无提示。

git push -u origin master

该命令则是将当前本地分支（通过git status可以查看repository当前所处的分支）与远程仓库origin的master分支对应。

#### 基本操作

##### push

在使用git push -u指定推送的远程仓库分支后，使用默认的git push命令即可快捷地将本地仓库内容推送至远程仓库。

##### fetch、merge和pull

当有多人对同一远程仓库操作，我们不能够确定远程仓库内容与本地差异是否会影响本地文件时，可以使用git fetch re_repository命令拉取远程仓库当前内容到本地，并与本地内容作对比，其中re_repository一般填远程仓库别名。

如果我们检查完成，对差异部分没有问题，可以使用git merge \<source_branch>命令将fetch的远程分支与当前分支合并。

当我们想要直接拉取远程仓库并将其与本地repository的分支合并时，我们可以使用命令git pull [re_repository branch][:localbranch]

其中re_pository是远程仓库名（一般填本地别名），branch是远程仓库分支名，localbranch为本地分支名，不指定时（不添加:）默认合并到当前所在分支。pull后所有可选参数都不指定时，默认拉取本分支跟踪的上游分支。

建议使用该命令的时候指定远程仓库名和分支。使用默认命令前，可以使用git remote -v命令查看当前pull和push跟踪的远程仓库分支，以避免unexpected的情况发生。

##### 强制覆盖--force

在某些情况下，我们希望用本地repository的内容，覆盖掉远程仓库的内容；或者当本地仓库的内容落后于远程仓库而无法通过git push提交时。我们可以使用如下命令强制替换远程仓库的内容。

git push --force origin /<branch>

其中force参数表示强制覆盖，branch填要覆盖的仓库分支名，origin即我们在本地对远程仓库进行指代的简称。

注意，由于这次覆盖是由本地仓库的内容进行的，所以输入上述命令后，默认需要在vim编辑器中为本次远程commit输入信息以说明本次覆盖的必要性。在vim编辑器中首先按下i，进入编辑（insert）模式，完成信息输入后，使用Esc退出insert模式，进入command模式，输入:wq保存并退出vim编辑器。完成本次覆盖。

##### clone

当我们想要将某个仓库的内容下载到本地空仓库时，可以使用git clone命令，具体格式如下

git clone git@github.com/\<url\>.git

其中url为仓库标识符，一般由用户名和仓库名组成。

##### rebase

对github commit有基本了解后，初期我们进行push或者多人对同一远程仓库分支进行协作，常常会导致本地仓库落后于远程仓库的版本，使用three way merge合并后，往往会在原远程仓库commit时间线上再添加一条commit时间线用于记录我们在本地进行的commit，这往往会增加commit时间线的复杂度，由此引出我们的本节功能。

rebase用于我们发现本地版本落后，拉取远程仓库，打算合并后push时使用，通过在git pull中添加参数--rebase使用，即

git pull --rebase

其作用相当于更新了远程仓库，让我们的本地commit基于最新的远程仓库（在没有冲突的情况下）进行推送，而不是之前拉取的远程仓库。

我们的本地commit记录会被放在已推送的commit后，使得commit时间线成为一条直线，削去分叉。
但rebase仅限于本地仓库拉取远程仓库还未推送合并commit记录时，一旦已经推送，则远程仓库的commit时间线无法更改。

##### github多账号管理

根据github的防滥用政策，个人只能持有一个免费个人账号和一个用于自动化工作的免费机器账号，否则新创建的账号会受到限制。但有时我们需要同时使用多个github账号用于远程推送。

下方给出相应的ssh连接配置文件模板，将下述内容命名为config文件，并保存在用户文件夹下的.ssh中，作为全局配置发挥作用。

```
# GitHub 账号 1：account_1-1
Host github-account_1
    HostName github.com
    User git
    IdentityFile ~/.ssh/<private_key>
    IdentitiesOnly yes

# GitHub 账号 2：account_2-2
Host github-account_2
    HostName github.com
    User git
    IdentityFile ~/.ssh/<private_key>
    IdentitiesOnly yes
```

特别地，每个账号仅在Host处书写账号姓名中的名，而不书写姓，private_key填写对应账号的ssh登录密钥中的私钥文件名。保存后，即可通过`ssh -T git@github-account_1`的形式，验证各个账号能否正常登录。

## 五、Docker

### 基本介绍

Docker使用当前系统内核，创建一个个彼此间相互独立，可以配置不同依赖和运行时并打包，不会影响操作系统的开源软件。其中包括以下概念：
- dockerfile，image和container，container即负责运行具体程序的隔离开发环境，其创建依赖image，container一旦关闭，其新进行的更改在没有进行保存(保存方式见下方[container与本地共享文件夹](#container与本地共享文件夹))。image为包含了运行程序与依赖的文件，dockerfile则是指导image中应包含哪些文件，安装哪些依赖的文件。
- Daemon，守护进程，负责管理本地image的创建，container的生成与管理等
- repository，仓库，存储了大量image的远程服务器
- client，客户端，通过命令行与Daemon交互，完成相应指令

### pick-up 牛刀小试

按照Docker官方文档安装Docker（社区版）后（Windows和Mac安装的是Docker Destop，Linux各版本系统则是Docker engine），若是Windows系统，想要使用Linux container，则还需安装WSL（Windows subsystem of Linux）。打开Docker，点击右下角终端标志在Docker Destop中连接到本地PowerShell打开终端，或直接打开Windows系统的PowerShell。这里作者为了保持git命令标志位的使用习惯，单横杆-跟缩写标志位，如-a，双横杠--跟全称标志位，如--all，实际上单横杠和双横杠并不关联标志位的使用。

使用命令`docker version`，查看docker版本，确认docker是否成功安装。

一般打开Docker Destop，主页没有错误信息提示，Docker正常运行，使用命令`docker login`使用软件登录信息登录Docker，使用命令`docker logout`即退出登录。

成功登录后，使用命令`docker image pull hello-world`从repository Dockerhub中拉取名为hello-world的image。

若上述命令执行后无错误信息，则说明image被成功拉取，使用命令`docker image list`查看本地所有的image，即可看到image “hello-world”。

使用命令`docker container run hello-world`，根据image "hello world"创建一个container并运行，使用该命令后命令行将会弹出"Hello world from Docker"等文字，输出所有信息后container将被终止运行。若本地没有名为"hello-world"的image，daemon将从repository中搜索并拉取。

使用命令`docker container ls -a`将展示本地所有container，-a标志位表示展示已终止的container，去掉该标志位将只展示当前运行的container。一般，经过上述步骤，本地将包含一个名为"hello-world"的container。

使用命令`docker container run -it ubuntu bash`将运行一个不会自动终止的container，该image提供了一个模拟的ubuntu系统，并以bash的形式交互。有关run命令的-it标志位，其为两个标志位的复合，分别为-i，提供交互，-t提供伪终端。

运行上述命令后，我们将进入一个模拟的ubuntu系统命令行，使用Ctrl+C快捷键可以暂时退出该container，使用命令`docker container ls`就可以看到正在运行的ubuntu container。

使用命令`docker container kill [container-id]`即可停止运行id指定的container，只要输入能唯一标识的id前缀即可，daemon会自行搜索container。

值得注意的是，按照我们使用的命令`docker container run [image-name]`，container终止运行后将不会删除caontainer文件，使用命令`docekr container rm [container-id]`即可删除id指定的container文件。我们可以使用命令`docker container ls -all`对命令效果进行验证。

如果我们想要container运行终止后删除container文件，可以在运行container时使用`docker container run [image-name] -rm`。被删除的container文件将不会出现在命令`docker container ls`的输出结果中，哪怕增加标志位-a。

### Dockerfile创建image

首先我们需要在项目根目录创建两个文本文档（建议放在项目根目录下，便于省略标志位执行默认操作）`Dockerfile`和`.dockerignore`,前者负责打包基础文件和环境制成image，后者用于控制哪些文件不被Docker打包进入image中。`.dockerignore`语法与`.gitignore`相同，每行写入一个文件或文件夹名(包含其相对于.gitignore的相对路径，文件夹需要额外在文件名后添加\\，以表示这是一个文件夹名)，表示忽略一个文件或文件夹。

然后编辑`Dockerfile`文件，此处仅写出部分常用的命令。

使用关键字`FROM <image-name:tag>`指定本image的基础image，打包image时会拉取基础image一并制成image文件，常用来导入项目的基础环境，如vue，node等，同时基础镜像的系统配置会与Docker的Builder共同决定你构建的image的系统。

使用关键字`COPY [file-name] [path]`选择需要打包进image的项目文件并移动至image的指定路径，一般将不需要打包的文件写入`.dockerignore`中，此处直接写`COPY . [path]`打包除`.dockerignore`中包含文件以外的所有文件。

当我们添加基础image后，就可以使用`RUN <command>`关键字运行基础镜像对应环境中的命令（也可以运行系统CMD中的命令），以使用bundle管理ruby gem Jekyll为例，在引入bundle image后，就可以使用指令`bundle install`导入Gemfile文件中的gem，一并打包进image。值得强调的是，如果我们要执行多个命令，我们最好只使用一个`RUN`关键字，将多个命令使用逻辑运算符&&连接。以避免image中不必要的性能消耗。

除使用关键字`RUN`在image构建过程中运行命令外，我们还可以使用关键字`CMD <command>`，在Daemon根据image创建并运行container时运行一条命令。值得注意的是，`CMD`只能执行一条命令，且在Dockerfile文件中写入后，无法通过`docker container run`添加标志位执行一条命令，否则该命令会覆盖掉Dockerfile文件中的命令。终端命令语法与容器系统保持一致，Linux系统使用base语法，Windows系统使用PowerShell语法。

编辑好Dockerfile和.dockerignore文件后，我们就可以使用命令`docker image builder -t <image-name[:tag]> <path>`，其中，在不指定tag的情况下，image默认tag为latest，path则为绝对路径或相对于当前CMD工作目录的相对路径。标志位`-t`则表示为image标识名字和标签。

### container与本地共享文件夹

container与本地共享文件夹（注，本节方法在Windows或MacOS系统下使用Docker Destop创建的Linux container同样有效）有两种方式，一种是卷挂载，另外一种是绑定挂载。卷挂载会在容器停止或删除时，将容器内指定路径文件夹下的文件存储在本地创建的卷(volume)中。而绑定挂载会在container运行时实时同步本地与container共享文件夹的变化。

#### 卷挂载

使用如下所示的添加--mount标志位的`run`命令`docker run --mount source=[Volume_name],target=[container_path] [image name]`即可将container中指定路径（必须为绝对路径）的文件夹下所有更改在容器停止运行或删除时保存至指定的卷中。

#### 绑定挂载

使用命令`docker run --mount type=bind,source=</HOST/PATH>,target=</CONTAINER/PATH>,<authority> <image-name>`即可运行一个绑定了本地指定路径文件夹与container内指定路径文件夹的container，且共享方式为绑定挂载，container对该共享文件夹的权限可以是ro(readonly，只读)和rw(readwrite,读写)。源地址（主机文件夹路径）可以是绝对地址，也可以是相对于执行命令时的工作目录的相对地址。目标地址（container文件夹路径）为绝对地址。

#### 补充

除了在创建container时添加标志位--mount，还可以通过以下命令将container中指定文件或文件夹移动至主机当前工作目录。

```docker
docker container cp [containID]:[/path/to/file]
```

其中container中的文件或文件夹路径为绝对路径。

### container与本地主机通信

####　端口绑定

在使用`docker container start [image-name]`创建container时可以增加标志位`-p [hostport]:[containerport]`，通过其后两个参数指定container与本地端口的映射关系，以`-p [8080]:[80]`为例，假设在container的80端口上运行着http服务，则主机可以通过localhost:8080访问本机8080号端口，获取container中运行的http服务，注意container端口需要使用在Dockerfile中使用关键字`EXPOSE`暴露以允许外部连接。

### 常用命令

#### container管理

使用命令`docker container run [image-name]`可以为image-name指定的image创建一个新的container并运行，使用标志位-rm可以在container运行结束后删除相应的container文件。使用标志位`<-it>`会提供container内bash交互。使用标志位`<--name>`可以为创建的container命名，不添加该标志位的情况下默认以image名字命名。

使用命令`docker container start [container-id|container-name]`可以运行id指定的container，container-id必须是本地存在的container，常用标志位同`run`命令。

使用命令`docker container ls`可以浏览本地正在运行的container，增加参数`<-a|-all>`可以浏览本地所有container。同时也会显示它们的id。

使用命令`docker container stop [container-id|container-name]`不会立刻终止container，而是等待其中的程序根据预设的停止保存处理过程结束后，再终止container。

使用命令`docker container kill [container-id|container-name]`会立刻终止container运行。

使用命令`docker container rm [container-id|container-name]`会移除id指定的container文件。

进入container后（使用标志位`-it`），命令行用户将从本地主机工作目录转为`root@container-id`形式（Linux容器内），使用快捷键Ctrl+C可以退出当前container运行的进程，使用Ctrl+D或输入exit可以退出container。

使用命令`docker container exec -it [container-id|container-name] \bin\bash`可以执行id指定的container中的命令行程序并进行交互。要求id指定的container必须正在运行。

在没有增加标志位`-it`时，可以使用命令`docker container log [container-id|container-name]`打印指定container中bash的输出。

#### 卷管理

使用命令`docker volume create [volume-name]`可以创建名为volume-name的卷。

使用命令`docker volume ls`可以列出所有卷。

使用命令`docker volume rm <volume-id|volume-name>`可以删除指定卷。

使用命令`docker volume prune`可以删除所有卷。

#### Dockerfile关键字

`FROM <image_name:tag>`:选定基础image
`COPY <local\path_to_file> <container\path>`:将除`.dockerignore`包含文件外的指定文件移动到container指定文件夹下
`WORKDIR <container\path>`:指定接下来终端在image中的工作目录
`RUN <command>`:运行指定命令
`EXPOSE <port_number>`:暴露container指定端口

### VScode远程连接container

由于小编目前使用深度有限，在container中使用vscode进行开发暂时只说明基本使用：包括创建一个新的容器(New Dev container)和在容器中打开文件夹(Open folder in container)，以及一个我在创建container中遇到的问题。

- 首先，您需要安装适合您系统的VScode和Docker。
- 然后，您需要运行Docker（Windows和MacOS打开Docker Destop即可），以Windwos为例，Docker Destop正在运行，会在底部图标状态栏中出现以下信息。

<div align = center> <img src = "{{ '/assets/image/notes_by_myself/UsingVScode/DockerIsRunning.png' | relative_url | uri_escape }}"> </div>

- 之后，打开VScode，下载插件Dev containers，插件如下图所示

<div align = center> <img src = "{{ '/assets/image/notes_by_myself/UsingVScode/Dev Containers plugin.png' | relative_url | uri_escape }}"> </div>

- 按F1打开命令面板，输入Dev Containers:new dev container，依次选择您想要安装的环境，以及额外配置，即可开始创建。
- 输入Dev Containers: open floder in container，选择您想要在container中打开的文件夹，同样选择适当的环境，以及额外配置，即可开始创建。
- 如果您更改了容器配置等，可以按下F1打开命令面板，选择`Dev Containers:Rebuild without cache
and Reopen in container`命令，即可应用修改并重新进入容器。

#### 牛刀小试-搭配python环境的容器

- 首先，请您确保已下载VScode，Docker，Dev Containers插件并运行。
- 以"在当前文件夹打开容器"方式为例。示例环境为"D：\python\helloworld.py"，python文件夹中仅有helloworld.py一个文件。如下图所示,由于我已经先行验证安装了环境，所以存在.devcontainer文件夹。

<div align = center><img src = "{{ '/assets/image/notes_by_myself/UsingVScode/python environment.png' | relative_url | uri_escape }}"></div>

- 按下F1打开命令面板，输入"Dev containers"，选择"Open folder in container"，如下图所示。

<div align = center><img src = "{{ '/assets/image/notes_by_myself/UsingVScode/open folder in container.png' | relative_url | uri_escape }}"></div>

- 点击命令后，在弹出的folder browse中选择当前文件夹python。
- 选择推荐的Alphia Linux系统，默认的python解释器版本，在当前文件夹添加配置文件，这里因为小编对python环境的要求非常轻量化，所以所有容器配置额外项都不勾选。
- 之后VScode会根据您所选的配置构建容器，等待下载和配置完成后，VScode会新打开一个窗口，并连接容器。假如一切顺利，您将会在终端看到如下相似信息。

<div align = center><img src = "{{ '/assets/image/notes_by_myself/UsingVScode/successed connection with container.png' | relative_url | uri_escape }}"></div>

- 同时VScode左下角提示当前处于`Dev Container: Alpine @ destop-Linux`远程环境中。
- 默认配置下，您在系统中的用户名为vscode(您可以使用命令`whoami`查看)，sudo指令无需密码，但如果您需要频繁的使用根用户，同时明白根用户的风险，可以在配置文件`.devcontainer`中取消最后一行`"remoteuser" : "root"`的注释，如下图所示，这将会在您每次连接容器时使用根用户登录。

<div align = center><img src = "{{ '/assets/image/notes_by_myself/UsingVScode/connect by root.png' | relative_url | uri_escape }}"></div>

- 运行您书写的python程序，确认python环境搭建成功。
 
<div align = center><img src = "{{ '/assets/image/notes_by_myself/UsingVScode/hello world.png' | relative_url | uri_escape }}"></div>

- 在我们按上述步骤配置的容器环境中，尽管安装了python解释器，但并不会附带安装包管理工具pip，如果您需要安装pip，请按照下述步骤进行。
- 首先，为容器安装CA证书包，使用命令`apk add --no-cache --allow-untrusted ca-certificates`，其中`apk`命令是Alphia Linux系统使用的安装命令，`--no-cache`标志位表示不存储临时的缓存文件，`--allow-untrusted`标志位表示本次安装允许不验证服务器的证书，因为此时容器并没有安装证书软件包，无法验证服务器提供的证书。下载完成后，使用命令`update-ca-certificates`更新根证书软件包。
- 然后，使用命令`apk add --no-cache py3-pip`下载python3版本的pip包管理工具。
- 最后，使用命令`pip list`验证pip是否安装成功。若出现如下python包清单，则证明安装成功。
  
<div align = center><img src = "{{ '/assets/image/notes_by_myself/UsingVScode/pip list.png' | relative_url | uri_escape }}"></div>

若您并没有使用根用户进行上述步骤，运行时出现错误，请尝试在每条命令前添加`sudo`。

#### 出现parse error

如果在VScode创建了新的远程连接窗口后，Terminal（终端）信息提示您命令未能执行，而命令中涉及中文字符，同时打开output页面，将输出源选为Terminal，提示parse error，同时有大片二进制字符串。

这大概率是因为您将系统用户以中文命名造成的，您需要更改VScode用户数据的存储地点，从您用户名下的文件夹改为不包含中文字符路径的文件夹。此处假设为\<path to folder>，运行以下命令：

```
code --user-data-dir "<path to folder>"
```

该命令将VScode的用户数据存储目录改为您指定的文件夹。

同时在用户环境变量中添加DOCKER_CONFIG，值同样为不包含中文字符路径的文件夹，更改用户环境变量TEMP的值为不包含中文字符路径的文件夹。这将使VScode创建容器绕过包含中文字符的路径，从而解决问题。

#### 在PyTorch container中进行深度学习训练

步骤详见文章[【2025深度学习环境搭建-1】在Win11上用WSL2和Docker解锁GPU加速](https://blog.csdn.net/m0_63070489/article/details/145798161)和[【2025深度学习环境搭建-2】pytorch+Docker+VS Code+DevContainer搭建本地深度学习环境](https://blog.csdn.net/m0_63070489/article/details/145813739)

问题一：国内镜像源从哪里找？

  腾讯和阿里云的镜像加速器仅允许在它们的内网中运行，需要租用他们的云服务器；而免费镜像源基本已经绝迹；我使用的是轩辕镜像，8元50G流量包，具体使用方式见轩辕镜像网站官方文档。

问题二：拉取PyTorch镜像时总是出现unexpected EOF

  如果您使用Windows或MacOS，且使用了并发下载，您可以尝试将最大并发下载数设置为1。打开Docker Destop，点击设置，选择Docker Engine，修改.json文件，增加`"max-concurrent-downloads": 1,`，若后续没有json对象，您应该删去对象中的`,`。

问题三：在Container构建过程中，上下文与Dockerfile文件不在同一父文件夹下导致构建错误

  错误信息形如：Error: Command failed: docker build -f C:\DEVCON~1\devcontainercli\container-features\0.89.0-1788940190356\Dockerfile-with-features -t vsc-deep_learning-218e2a53a458c28d6f9294d6399b02aa682edb586849d89db435f567f8b14317 --target dev_containers_target_stage --build-arg _DEV_CONTAINERS_BASE_IMAGE=dev_container_auto_added_stage_label c:\deep_learning

  其中Dockerfile-with-features文件位于`C:\DEVCON~1`下，调用命令的上下文位于`C:\deep_learning`下。若出现该问题，建议您将本地项目在WSL中创建副本，再通过VScode的WSL插件，打开WSL中的项目副本后，再执行容器构建。创建WSL中的副本参考如下命令：`mkdir -p ~/projects`，路径中的`~`指代`home\user`文件夹，在用户文件夹下创建`projects`文件夹；使用命令`cp -r /mnt/c/deep_learning ~/projects/`将项目文件夹复制到`projects`文件夹下，一般`/mnt/c/..`是C盘在WSL中的挂载位置，若您对挂载位置进行了更改，请一并修改指令参数，在WSL终端中使用指令`code ~/projects/deep_learning`可以快捷使用VScode打开WSL中的项目副本。

## 六、Bash

### 1. 基本认识

我们在如今图形用户界面系统使用的命令行应用（各类shell），往往是经过处理过的图形界面应用，而不是实际的shell。

当我们进入此类程序后，光标前的信息根据不同的shell应用会有所不同，以Ubuntu WSL中的bash而言，以'user_name@computer_id:<work_directory><label>'的形式表示当前登录的用户名，登录设备的名称，当前工作目录和权限标签，其中若`label`为`$`则说明是普通用户，若为`#`则说明是root用户，拥有比普通用户大得多的权限，特别是有关系统配置方面，使用命令`sudo -i`，并输入预设的或新设置密码登录，即可切换到root用户，以`root@computer_id:<work_directory><label>`的形式显示，特别地，`sudo`命令其实意为`switch user do <command>`，也就是切换用户执行作为参数传入的指令，在没指定用户名时默认切换`root`用户，`-i`标志位可以记为`--login`，也就是仅切换并登录该用户。

bash中的命令有以下几种，分别为可执行程序，一部分位于目录`/usr/bin`下，shell内建（built-in，shell内固定拥有的）命令，shell脚本/函数和通过别名（alias）自定义名称的命令，通过`type`命令我们可以查看所有命令的描述信息，例如`type`命令就是shell内建命令。

对于可执行文件的命令，使用`which`可以找到可执行文件所在的目录，which也是一个可执行文件，在Ubuntu中，其位于`/usr/bin`。

如果我们要获取一个命令的帮助信息，对于内建命令，我们可以使用`help`这一内建命令；对于可执行程序，我们可以尝试增加参数`--help`，一般开发者会设计打印出该命令的帮助信息并在命令行中阅读，使用`man`命令，也可以打开开发者为可执行程序编写的帮助手册(manual)，如果有的话。

我们可以使用`alias`命令为已有的单条或多条命令创建别名，形式类似于`alias <name>='<commands>'`，在`commands`中如果要添加多条命令，使用半角分号`;`间隔。

使用不加任何参数的`alias`可以查看当前bash中有哪些已创建的别名，使用`unalias <alias>`可以删除已有的别名。需要注意的是，通过上述方式创建的别名会在重新启动bash时删除，并未做持久化处理。

### 2. 文件系统

Linux系统不同于Windows系统，文件系统只有一棵倒置的树，所有（网络）设备都会比当作文件挂载到指定位置进行统一管理，以WSL为例，若安装WSL的Windows系统有两个盘，盘符分别为`C`和`D`，则默认情况下，在bash中，你可以在`/mnt/c`和`/mnt/d`中找到被挂载在此处的Windows文件系统，`mnt`意味`mount`，在计算机系统中释义为接入存储设备或文件系统并访问。

使用`file`命令可以查看指定文件或文件夹的属性，包括类型和保存格式的简单描述。

不只是Linux系统，大部分系统索引文件都可以通过通配符方式，对于文件（夹）标识符，`*`表示任意字符，一个`?`表示一个任意字符，通配符可以搭配普通字符混用实现更复杂的名称索引，比如我们想要搜索名为`test`所有文件，我们可以使用`test.*`的形式进行查找。

通配符还使用`[<char-set>]`表示`char-set`中的一个字符，添加`!`，可以取补集，`[!<char-set>]`表示不在`char-set`中的一个字符，比如`[abc]`表示a、b或c，`[!abc]`表示不是a,b和c的一个字符。

`[:<specific_set>:]`表示一些预设的字符集，比如`[:alpha:]`表示包含26个英文字母的字符集，`[:digit]`表示包含10个阿拉伯数字的字符集，`[:alnum:]`表示包含英文字母和阿拉伯数字的字符集，`[:lower:]`表示包含小写英文字母的字符集，`[:upper:]`表示包含大写英文字母的字符集。

但这种通配符功能有限，一般通过`grep`使用正则表达式进行更复杂的字符串匹配。`grep`命令允许接收复杂的正则表达式，并输出当前目录下与正则表达式匹配的文件和文件夹。搭配`$(grep ..)`和管道运算符`grep .... |`，允许我们通过`grep`对指定的多个文件进行批处理。

这些用于匹配字符串的表达式可以作为参数传入命令进行批量操作。

文件系统中大部分文件为文本文件，可以使用文本编辑器在命令行界面中操作，比起使用`less`，我们可以使用`vim`编辑器。

#### （1）工作目录

包括Linux各种分发版在内的大部分系统，都采用树状结构组织文件，并以倒置的形式向用户展示，目录树的根据即根目录。

##### pwd

使用`pwd（print work directory）`命令可以打印出当前工作目录，读者可能好奇，既然工作目录已经通过在`1.`中提到的形式展示出来，为什么还需要`pwd`呢？这是因为路径缩写的存在，`bash`中使用`~`表示目录`/home/<user_name>`，也就是当前登录用户的`user`文件夹，其对该文件夹默认用户完全的权限。路径中的`/`表示根目录，以`/`开头的路径会被自动归类为绝对路径。

##### ls

使用`ls`命令可以打印作为参数传入的文件夹路径下所有的文件，在不传入参数时默认打印当前工作目录下的文件，特别地，在不使用`-a\--all`标志位时，不打印隐藏文件，以`.`开头的文件都隐藏文件。

如果你在阅读时进行了尝试，你可能会发现`ls -a`打印的目录下文件，包含`.`和`..`，其实这分别表示当前目录和父目录，将`-a`替换为`-A`或者`--almost-all`将不会显示`.`和`..`。

对`ls`命令增加参数`-d`，表示展示指定目录，而不是指定目录的下的文件和文件夹。

增加参数`-i(id/information)`会打印出所有文件（夹）的存储空间标识符，总在每条记录的最开始。

增加参数`-l`表示以长格式打印每个文件或文件夹。此时每个文件或文件夹将独占一行，且每条记录开头必然是`<type><owner_access><owner_group_access><other_access> <link_total> <owner> <owner_group> <size by Bit> <last_time> [name]`。

`type`用一个字符表示，指示文件或文件夹类型，若该条记录描述文件夹，则该位置符号为`d`，若描述链接文件，则该位置符号为`l`；`link_total`表示硬链接该文件/文件夹的总数，具体含义请见后续内容；`owner_access、owner_group_access`和`other_access`分别用三个字符表示文件/文件夹拥有者、拥有用户组和其他用户对该文件\文件夹的访问权限；`owner`和`owner_group`则表示该文件的所有者和所有用户组，`size by Bit`表示该文件或文件夹的大小，默认单位为字节，增加标志位`-h`或`--human-readable`，将根据文件大小自行增加`K`和`M`等单位表示`KB`或`MB`。

`last_time`则为该文件/文件夹的最后修改时间；`name`则为该文件或文件夹的标识符。

增加标志位`-F`，则会强制列出`name`及文件类型标识符，若为文件夹，则会在原有的`name`后增加斜杠`/`。

标识位`-r`表示逆序排列，标志位`-t`表示按最后修改时间排序，默认按最新更改文件的顺序排列，标志位`-S`表示按文件大小排序，默认大文件在前。注意，标志位是区分大小写的，`-s`和`-S`是不同的标志位。

bash支持多个短标志位(以单横杠-开头的标志位)的连续写法，比如我们使用`ls`标志位想同时添加`l`,`t`,`F`,`A`标志位，我们可以直接使用一个短横杠作前导符，以`-ltFA`的形式书写所有标志位。

##### cd

使用`cd（change directory）`命令可以更改当前工作目录，将传入的路径作为新的工作目录，支持绝对路径和相对路径，默认相对路径相对于当前工作目录，使用`./`表示当前目录，开始书写相对路径，但默认省略不写，假设当前工作目录下有一个名为`test`的文件夹，则可以使用`cd test`替换`cd ./test`命令。使用`cd ..`可以移动至当前文件夹的父文件夹；使用`cd -`可以移动至相邻的上一工作目录。

#### （2）对文件(夹)进行操作

##### mkdir

`mkdir`命令用于创建目录，传入的参数将作为新建目录的标识符，可以连续传入多个参数，创建多个目录，不同目录表示符使用空格隔开，形如`mkdir <dir-1> <dir-2> ...`

我们可以通过增加标志位`-p(parent)`来递归地创建参数中在当前工作目录不存在的父文件夹，比如`mkdir -p test1/test`，这会在pwd创建folder test1，并一并创建test1的子文件夹test。

##### cp

`cp`命令可以复制文件和文件夹到指定位置，至少要传入两个参数，分别是`source_file`和`object_file`，形如`cp source_file object_file`，可以传入多个参数，最后一个参数作为`object_file`，其余参数作为`source_file`，形如`cp source_file1 source_file2 ... object_file`。

在复制文件夹时应增加标志位`-r(recursive)`，递归式地复制，这会连同`source_folder`中的子文件夹一并复制，包括子文件夹地子文件夹，直到复制完所有文件。

添加标志位`-i(interactive)`可以让所有`cp`行为向用户询问，避免未预料的情况发生；添加标志位`-v(verbose)`会输出复制过程中的详细信息。

添加标志位`-u(update)`，会对比源文件（夹）和目标路径下的文件（夹），只复制目标路径下没有而源文件（夹）有的文件（夹），或源文件（夹）中最近更新时间晚于目标文件（夹）中同名文件（夹）的文件（夹）。

添加标志位`-a(archive)`会将源文件（夹）的拥有者，访问权限等一并复制到目标路径下的副本上。

##### mv

`mv`命令可以将指定文件（夹）移动到指定目录下，源文件（夹）不会保留，所以也可以用于对文件（夹）进行重命名。该命令要求最少传入两个参数，分别表示源文件（夹）和目标文件（夹），若源文件（夹）和目标文件（夹）处于同一路径下，则效果等同于对文件重命名；在传入多个参数时，最后一个参数作为目标文件（夹），其余参数作为源文件（夹）。

`mv`命令在仅接收两个参数时，若目标文件（夹）不存在会自动创建，但涉及多个参数时，不会自动创建不存在的目标文件（夹），需要用户自行确认目标文件（夹）存在。

添加参数`-i`，会在涉及覆盖等特殊情况时询问用户；添加参数`-v`，会输出命令执行过程中的详细信息。

添加参数`-u`，将会在如`cp`中所述的合适情况下减少进行IO操作的文件。

需要注意的是，`cp`和`mv`命令对于同名文件夹的处理不同于同名文件的完全替换，而是继续进入同名文件夹，对其中的文件继续进行操作。举例来说，旧和新文件夹都命名为foler，我们用folder_source指代源文件夹，folder_object表示新文件夹，folder_source中包含`1.txt、2.txt、3.txt`三个文本文件，folder_object中包含`1.txt、4.txt`两个文本文件，进行`cp`或`mv`操作后，folder_object将包含`1.txt、2.txt、3.txt、4.txt`四个文本文件，前三个文本文件源于folder_source，`4.txt`源于folder_object。

##### rm

`rm`命令可以删除指定文件（夹），允许输入多个参数进行批量删除，基本命令形式为`rm -r <file1> <folder1> ...`。允许使用通配符，比如删除test文件夹下的所有文件，可以使用`rm -r test/*`。

在删除文件夹时，应增加标志位`-r`，递归地删除所有文件夹。

增加标志位`-i`，会在每次删除时询问用户，增加标志位`-v(verbose)`会输出操作过程中的详细信息；若增加了标志位`-f(force)`，`-i`将不会起作用，所有操作静默处理，且目标文件（夹）不存在的情况下也不会弹出错误信息。

### 3. 输入输出流控制

bash中可以使用重定向符`>`和`>>`对标准输入流(stdin)、标准输出流(stdout)和输出错误流(stdeer)的信息进行重定向，写入文件，或借助文本编辑器等执行程序阅读缓冲区的内容。

两个重定向符的区别在于，`>`在写入文件时采用覆写的方式，哪怕重定向执行过程中出现错误，比如作为写入源的命令执行错误，没有输出或输出为空，也会对文件进行覆写，导致接收输出流的文件变成空文件，但也可以利用这点，通过`> <file>`命令将指定文件覆写为空文件。

而`>>`则在写入文件时采用追加的形式。无论是`>`还是`>>`，在作为接收源的文件不存在时，都会创建该文件再进行写入操作。

在仅使用`>`和`>>`时仅对标准输出流stdout进行重定向，若我们想要对其他流进行重定向，需要使用流标签，在bash中，stdin的标签为0，stdout的标签为1，stdeer的标签为2，我们可以通过在`>`前增加标签，指定重定向的流，还可以通过与`&`运算符同时重定向多条流到同一接收源，特别地，同时控制stdout和stdeer，我们可以使用`2&>`，省略stdout标签`1`和stdeer标签`2`，常见的形式如`<command> &> <file>`，会将`command`包含错误信息在内的输出结果写入指定文件`file`中。

可以使用重定向符`<`将输入流来源从键盘更改为指定文件。

想要在bash中打印内容，都需要通过标准输出流，也就是说，所有在bash中有输出的命令或程序，都可以通过管道运算符|或重定向符>，将原本要在bash中输出的内容，作为其他命令或程序的输入，不过应注意后续命令或程序对标准输入作为输入的兼容性和命令格式。

#### 管道控制符

使用管道控制符`|`可以让我们方便地某一命令的输出当作下一命令的输入，这需要借助输出流。在使用`vim`阅读其他命令输入信息时，需要使用`vim -`的形式，否则vim会提示要阅读的内容不来自终端而自行中断阅读，在退出时，同样因为stdin的内容只存在于缓存区中，vim会提示有没有保存的更改，如果你不需要将内容以文本形式保存，使用`:q!`强制退出即可。

比如程序cat，基本格式为`cat <file>`，cat会将文本文档中的内容打印到bash中，增加标志位`-A`会显示文档中原本不可见的控制字符，比如用于表示一行结束的`$`。

#### 拓展

在我们输入命令到终端执行命令，之间还存在一个解释拓展的功能，比如我们使用通配符匹配批量文件，在执行前，会先将所有被匹配的文件作为参数传入命令后再执行。

如果我们想要确定自己编写的指令会如何拓展，可以使用`echo`命令，比如我们想要确定在当前目录下，终端会如何拓展`s*`这个匹配式，我们就可以使用指令`echo s*`。

除了文件名通配符拓展，`~`也是一个可以被拓展的符号，它往往被解释为当前用户的用户文件夹，Ubuntu中的root用户，执行指令`echo ~`，默认会打印`\root`。

特别地，`echo`还可以用来打印变量值，在bash中，变量以`$<var_name>`的形式读值，通过`<var_name>=<var_value>`的形式创建，没有写入`.bashrc`或进行保存的变量将在bash重启后清除，假设我们要读取一个名为`HOME`的变量值，我们就可以通过`echo $HOME`的形式读取，其值为当前用户的用户文件夹路径。需要注意的是，哪怕我们尝试读一个不存在的变量值，`echo`指令也不会报错，而是输出一个空行。

使用`$((<equation>))`的形式可以声明一个运算式，支持`+-*/`和求余`%`以及幂运算`**`，需要注意的是bash只支持整数作为运算数，`/`也是整除，不会产生小数结果，使用`echo $((<equation>))`的形式可以打印运算式结果。

使用`{}`搭配`echo`可以输出指定形式的字符串，`{}`前后允许增加字符作为前导和后缀，花括号中允许添加多个字符，不同字符间使用`,`隔开，比如`{A,B,C}`，对于数字和字母允许使用`..`简写数个连续字符的书写，比如前面的`{A,B,C}`，可以简写为`{A..C}`。

`echo front{1..3}behind`的输出结果为`front1behind front2behind front3behind`。当存在多个花括号时，优先遍历最右侧的花括号，`echo {Jan,Feb,Mar}-{1..10}`的输出结果为`Jan-1 Jan-2 .... Feb-1 Feb-2 ..... Mar-1 ... Mar-10`，`echo`命令展示了终端是如何拓展我们输入的字符串的。

除上述所述外，还有一种拓展允许我们将其他命令的输出结果作为输入参数，只需要在前增加`$`并用括号包括即可，比如`echo $(ls)`，增加括号是为了与拓展出变量名作区分。

在向`echo`传入非上述拓展形式字符串的参数时，`echo`只会输出与传入参数相同的字符串，比如`ehco root`，输出结果为`root`。这也是`echo`的含义，回声。

有时我们希望上述拓展形式的字符串仅仅只是普通的字符串，不需要bash对其进行相应拓展，我们可以使用单引号`'`和双引号`""`包括这些字符串，双引号不会屏蔽`$`相关的拓展，而单引号会屏蔽所有拓展。

除了拓展会涉及有特殊含义的字符，有特殊含义的字符还有转义字符反斜杠`\`，使用反斜杠可以将具有特殊含义的字符转换为普通字符，包括反斜杠自己，比如`\\`就只会被bash理解为一个普通的反斜杠，我们可以使用命令`echo \\`验证这一点。反斜杠还可以让原本不具有特殊含义的字符转换为控制字符，比如`\a`表示铃声，`\b`表示退格(backspace)，`\n`表示换行，`\r`表示回车（return carriage），`\t`表示横向制表符。需要注意的是，这些转义字符需要在禁止拓展的字符串中才能发挥作用，也就是说，需要使用单引号或双引号包含，同时给`echo`增加标志位`-e`才能让它解释转移字符。我们可以使用`echo -e '\a'`命令来触发铃声效果。

### 4.权限管理

在这里我们先补充之前有关文件类型的知识，使用`ls -l`命令我们可以查看指定文件的详细属性，在不展示文件存储空间id的情况下，前十个字符表示文件类型（一字符），owner、group和other权限（各三字符）。

常见的文件类型包括`-`(普通文件)，`d`（目录），`l`（链接文件）、`c(character)`（字符设备文件）、`b(block)`（块设备文件）。

权限按照读写执行的顺序排列，显示`-`表示没有该位置对应的权限，显示`r,w,x`表示拥有指定权限（依次是读，写和执行）。文件各权限具体含义依次为允许读文件，允许编辑文件（不包括文件重命名和删除），允许执行文件（同时必须需要允许读文件）；文件夹各权限具体含义依次为允许列出目录内容（同时必须允许目录被作为对象执行的权限x），允许修改目录内文件（包括文件重命名和删除文件，同时必须目录`x`权限），允许目录作为命令被执行对象。可以看出，对于文件来说，最基本的权限为读权限`r`，对于文件夹来说，最基本的权限为执行权限`x`。


#### （1）chmod更改文件（夹）权限

使用命令`chmod`（change mode）可以更改指定文件或文件夹的权限，设置权限可以通过八进制参数和符号参数两种方法。首先是八进制，每位八进制的二进制从高位到低位对应的权限依次是`r`,`w`和`x`，二进制值为一表示允许对应权限，每位八进制从高位到低位依次对应owner,group和other的权限，假设有一个名为test.txt的文件，使用命令`chmod 764 test.txt`，则允许owner`r、w`和`x`，gropu`r`和`w`，以及other`r`。

然后是符号参数，用一串字符串表示对权限的设置，字符串的开头应先声明需要更改权限的对象，若没有则默认对所有对象的权限（与输入a的效果相同）都进行更改，`u`表示设置owner的权限，`g`表示设置usergroup的权限，`o`表示设置other的权限，`a`表示设置所有对象的权限，允许添加多个操作对象；其次是增加`+`，删除`-`权限和`=`设置指定权限并不允许其他权限；最后则是具体权限`r`,`w`和`x`。若要连续使用多条字符串进行权限操作，不同操作字符串之间用逗号`,`隔开。

`u+x,go=rx`这串字符串含义为，owner增加执行权限，group和other权限设置为允许读和执行，不允许写。

#### （2）passwd为账号设置密码

普通用户可以通过执行`passwd`设置自己的密码，需要输入旧密码和新密码，如果新密码和旧密码太相似，新密码太短或太容易被字典爆破，bash都不会允许新密码的设置。

root用户可以通过执行`passwd <user_name>`来为指定用户设定密码，只需要重复输入两次新密码即可。

#### （3）chown更改文件属者和属组

root用户以`chown [<owner>][:<group>]`的形式执行`chown`（change owner）命令可以更改文件（夹）的拥有者和用户组。

#### (4) sudo切换root用户

上述很多指令往往都需要root用户才能使用，普通用户可以根据bash设置，在有限的被允许命令上允许作为root用户执行，只需要在命令前增加`sudo`即可，若以root用户执行的命令在被允许范围内，用户往往只需要输入自己的登陆密码即可。假如普通用户像切换到root用户，可以使用`sudo -i`，增加标志位`-i`，输入相应密码后，即可切换到root用户。

#### （5）一些特殊权限

文件（夹）权限除我们之前提及的`r、w`和`x`权限外，其实还有一些特殊权限，在使用八进制表示权限时，其位于权限码的最高位，三位二进制从高到低分别表示`setuid`、`setgid`和`sticky`；`setuid`表示在执行被设置该权限文件时，将不会以当前用户的id运行，而是替换成该文件所有者的id运行；`setgid`表示在被设置该权限的目录下创建文件（夹）时，新文件（夹）的usergroup将会被设置为父文件夹设置的usergroup，而不是创建用户的默认属组（一般在Ubuntu中每个用户的primary usergroup都是仅包含其自己一个成员，并以用户名命名的usergroup）；`sticky`表示在被设置该权限的目录下，不能够删除和重命名其中的文件，除了该目录的owner、被操作文件的owner和root用户。

增加`setuid`和`setgid`权限，用八进制表示的话，只需要使用`chmod 4XXX ...`或`chmod 2XXX ...`；用符号表示的话，则为`chmod u+s ..`或`chmod g+s ..`，注意到两个权限使用相同的符号`s`，具体设置哪个权限，由前方的`u`或`g`决定。在使用ls -l命令展示时，两者分别借用owner或usergroup权限中的`x`位表示，将其替换为`s`，若该文件未给owner或usergroup设置`x`权限，则显示`S`，反之则显示`s`。特别地，如果一个文件owner没有被给予x权限，但设置了setuid，即使owner自己无法执行该文件，但其他拥有x权限的用户却可以以她的uid执行该文件。

增加`sticky`权限，若用八进制表示的话，为`chmod 1XXX ...`；用符号表示的话，则为`chmod +t ...`。使用ls -l表示时，`sticky`权限占用的则为other权限中的`x`位表示，显示字符`t`。若使用`chmod u+t`或`chmod g+t`的形式表示，粘滞位不会被设置，也不会有什么其他影响。

你可能好奇，如果setuid被赋予到目录上，会发生什么情况，事实上并不会有什么特别的情况发生，但setgid被赋予到文件上，会让该文件被执行时以文件usergroup的gid运行，而sticky被赋予到文件上，也并不会有特别的情况发生。

#### （6）权限掩码umask

在我们创建文件（夹）时，文件（夹）具有默认权限，这个默认权限由掩码`umask`决定，掩码不能够设置上述的三种权限，只能设置三种用户的三种权限，但掩码的默认写法仍然使用四位八进制，最高位八进制仅提示存在三种特殊权限，剩下三位八进制则为八进制表示权限取反的结果，在掩码中位值为1的权限将不会被设置，位置为0的权限则将被设置，其余与八进制权限表示法均一致。默认掩码可能是`0022`或者`0002`，前者表示usergroup和other不具有w权限，后者表示other不具有w权限。

可以使用不带参数的命令`umask`查看当前的掩码，传入参数可以更改掩码，比如`umask 0022`。你可以尝试传入参数`1022`或其他最高位不为零的掩码，再使用`umask`打印更新后的掩码，最高位仍然是零，比如是`0022`。

### 5. vim

vim是增强版的vi，vi的名字取自visual，是拥有相当长历史的一款编辑器，而如今现代化的Linux系统Bash中基本都内置了vim。在bash中，只要使用形如`vim <file>`的形式，就能够使用vim来编辑文件。简单来说，vim包含两个模式，分别是命令模式（normal）和插入模式（insert），我们可以在编辑器底部或顶部看到当前的模式，命令模式下我们使用键盘输入的文本不会直接作为文件内容，而是作为命令串被识别，执行特定的功能，默认进入vim时编辑器处于normal模式，在命令模式下，按下`i`键，我们将进入插入模式，插入模式下与我们常见的文本编辑器使用体验相似，按下`Esc`或`Ctrl+[`等特定按键，我们可以回到命令模式。在编辑完成文件后，我们需要回到命令模式，输入`:q`退出，输入`:q!`强制不保存退出，`:wq <file_name>`保存后退出。

注意，本文叙述的段为逻辑行，即VScode中共享同一编号的文本，而行则为段中根据窗口大小而切分的，视觉上的一行。

#### （1）命令模式

在命令模式下，我们可以使用简单按键进行光标移动，文本删除等操作。先来介绍光标移动，我们使用`j`键可以向左移动一字符的光标，`l(L)`向右移动一字符的光标，`j`向下移动一段，`k`向上移动一段，`gj`向下移动一行，`gk`向上移动一行，需要注意的是，命令模式下光标处于选中文本的状态，实际位置为选中文本的左侧，同时光标最多只能选中一行最右侧文本，也就是说，光标是无法移动到一行最右侧字符的右侧的。按下`w`键移动到下一个单词的开头，按下`b`键移动到前一个单词的开头，大写的`B`或`W`会在移动过程中忽略标点符号。上述所有按键都可以以`<number><command>`的形式进行执行数量的移动，比如`3w`表示移动到当前单词往前数，第三个单词的首部。

使用G键可以让我们方便到到达指定段或文件首和尾，输入大写`G`，光标会迅速移动到文章最后一段的开头，使用`<number>G`的形式我们可以将光标移动到指定段的开头，比如`1G`我们将会回到文件首个字符处。

使用`0`和`^（6上方的字符）`可以让光标移动到本段和不包含空白符（包括空格，制表符等）的段首处；使用`$(4上方的字符)`可以让光标移动到段尾字符处。使用`o`可以在本段下方新起一段，并将光标移动至新段段首，使用大写的`O`可以在本段上方新起一段，并将光标移动至新段段首，同时切换到编辑模式。同样地，使用`g0``g^`和`g$`，我们可以将光标移动到行首、不包含空白符的行首和行尾。

那么我们该如何在命令模式下，让光标出现在一段最后字符的右侧呢。在光标选中一段最后的字符后，按下`a`键，vim将切换到编辑模式，同时光标移动到这段的最后，位于最后字符的右侧；按下`A`键，vim将切换到编辑模式，同时光标移动到这段的最后，而无需你移动光标到选中指定文本。

使用`dd`可以删除整段，使用`<number>dd`可以删除包含当前段在内以及下方共number个段落；使用`x`可以删除选中的字符，使用形如`<number>x`的形式可以删除包括选中字符在内和之后共number个字符。

使用`u`可以撤销最近一次操作。

相比之下，编辑模式能够做的并没有什么特殊的。

由于中英文差异，英文一个单词由多个英文字母组成，常用的单词长度范围跨度较大，连续使用退格键不如使用vim提供的ciw或diw，同时英文间不同单词使用空格和标点符号隔开，分词逻辑非常简单的同时确保了响应速度。而中文则大为不同，不建议使用vim编辑中文文档，建议使用vim编辑代码和英文文稿。

### 6.归档与压缩

不同于以往我们较为熟悉的压缩概念，在Linux中，压缩被分为了归档和压缩，Linux中gzip的压缩基本单位为单个文件，gzip无法压缩文件夹，默认情况下，在压缩文件时，gzip会使用压缩后的gz文件替换掉源文件，gz文件命名格式默认为<source-file-name>.gz，source-file-name包含文件标识符和拓展名。

归档则会将指定的文件夹、文件合并，保留文件夹中的组织结构，输出一个归档文件，也就是说，我们常说的压缩概念，包括Linux中的归档和压缩操作。

#### gzip

gzip命令可以压缩指定文件，允许同时指定多个源文件，也允许接受标准输入，将压缩结果写入到标准输出中。基础的命令形式为`gzip <file1> <file2> .. `

增加标志位-c，可以将压缩结果写入标准输出中，而不是文件系统中覆盖源文件，也可以利用这一点，自定义压缩文件名，使用 > 将标准输出字符流写入指定文件即可。

增加标志位-d，可以解压缩gz文件，形式如 `gzip -d <gz-file-name> `。

增加标志位-r，可以压缩文件夹下的所有文件，形式如`gzip -r <folder-name>`；同样地，也可以搭配-d，解压缩文件夹下的所有压缩文件，形式如`gzip -dr <folder-name>`。

增加标志位-f，可以在同名压缩文件存在的情况下用新的压缩文件强制覆盖。

增加标志位-<number>，可以指定压缩程度，number包含1~9，数字从小到大，压缩程度越大，压缩速度越慢，使用--fast和--best可以分别指代-1和-9。

增加标志位-t，可以检查压缩包是否完整无误。

对于压缩（文本）文件，可以使用命令zcat阅读其中的内容，类似于cat，zcat同样会将执行结果写入标准输出。

#### zip

在Linux系统发行版中，由于与bash特性的兼容问题，gzip和bzip2始终是此类系统中更常用的压缩程序，zip也有Linux版，不过更常用来和Windows系统进行文件交换。

zip命令的基本形式为`zip <zip-file-name> <source-file-name1> <source-folder-name2> ...`，zip在bash中的压缩仍然为我们印象中的压缩，同时包含了bash中的归档和压缩，zip也可以同时压缩文件和文件夹。不过需要注意的是，在压缩文件夹时，如果没有增加flag -r，则zip压缩文件中将只包含与被压缩文件夹同名的空文件夹。

unzip命令可以解压zip文件，基本形式为`unzip <zip-file-name>`，这会在pwd将压缩文件按zip内的组织形式解压出来，不同于Windows系统中，会额外为zip内文件生成一个名称为<zip-file-name>的父文件夹，zip默认不会在Linux中执行该操作。

增加flag -l，可以不解压zip文件，而是列出zip中的所有文件，帮助用户预先了解解压后的内容。形如`unzip -l <zip-file-name>`。

使用`unzip <zip-file-name> <source-file-name>`可以只解压zip文件中的指定文件和文件夹。需要注意的是，在文件夹名后使用斜杠/表示这个标识符指定文件夹，但仅指定文件夹，并不会连同文件夹下的文件和文件夹一并解压缩，只会解压缩一个名为指定值的空文件夹，需要在斜杠后使用通配符*。举例来说，有一个名为test.zip的压缩文件，其中压缩了两个文件夹，分别为test-1和test-2，两个文件夹中都有file-A和file-B，假如我们想解压test-1文件夹和其下的两个文件，我们应该使用命令`unzip test.zip test-1/*`。

#### tar

tar命令用于将文件和文件夹归档。基本形式为`tar cf <archive-file-name> <source-file1> <source-foler1> .. `，archive-file-name作为归档文件的标识符。

需要注意的是，若用来指向文件的地址中包含文件夹，则归档文件也会一并将文件夹列入，例如tar cf test.tar test-1 test2/file-A，被列入归档文件的文件包括test-1文件夹和其下的文件，test-2文件夹和其下的file-A文件，而test-2文件夹下的其余文件则不会被列入。

因此，我们需要注意文件的表示，并适时通过flag -C切换tar执行归档操作时的工作目录，命令形式为`tar cf test.tar -C <wd> <file|folder>`，还是以上述例子讲解，若我们不想test-2文件夹被列入归档文件，我们可以使用`tar cf test.tar test-1 -C test-2 file-A`，形成的归档文件将仅包含test-1文件夹和其下的文件，以及file-A，test-1与file-A在目录中的层级相同。

需要注意的是，tar的包含路径中的文件夹这一默认归档行为，是为了尽量保存归档时，源文件的目录结构，若在更换wd后，处于同一目录层级的文件出现同名情况，将会发生覆盖行为。

使用基本形式`tar tf <tar-file-name>`，可以查看归档文件中的归档内容；使用基本形式`tar xf <tar-file-name>`可以在pwd中释放归档内容，使用`tar xf <tar-file-name> <source-file-name>`可以释放归档文件中的指定内容。

不同于zip，tar在归档和释放归档文件夹时，会一并归档和释放归档文件夹下的文件和文件夹。

不同于gzip程序，增加标志位-d将压缩结果写入标准输出中，将目标压缩文件名替换为段横杠-，可以让tar将归档结果文件名写入标准输出，形如`tar cf - <source-name> | ...`；增加flag --file-from=-，或简写为-T，可以让tar接收来自标准输入的输入，形如`... | tar cf <tar-file-name> --file-from=-`或`... | tar cf <tar-file-name> -T`。

### 7.文件查找

除了拥有多种查找类型的find命令外，还有专精于字符串匹配和处理的命令grep，global regular expression print，全局正则表达式打印命令。

#### grep

grep依托正则表达式实现复杂字符串的匹配查找，查找范围为文本文件内容。基本形式为`grep [flag] <regular-expression> <file1> <file2> ....`，标志位flag控制grep命令查找和打印的方式，正则表达式用于匹配文件内容。当grep从标准输入中接收内容时，省略<file1> <file2>不写即可，也就是`... | grep [flag] <regular-expression>`，也可以按惯例在文件处插入占位符-，即grep [flag] <regualar-expression> -。值得强调的是，标准输入中的内容被视作一个文件，也就是说，ls .. | grep [flag] <regular-expression>` grep只会匹配ls列出的文件名，而不会匹配文件名中的文件内容，从标准输入中grep，等价于`grep [flag] <regular-expression> <stdin-file>`。

增加标志位-i，grep会忽略大小写区别；增加标志位-v，grep会打印不匹配正则表达式内容的行，不加该标志位，则打印匹配正则表达式的行；增加标志位-c，grep只会打印匹配行数，而不会打印详细匹配内容；增加标志位-l，grep只会打印存在匹配内容的文件，不打印具体匹配到的行内容，反之，增加标志位-L，grep只会打印存在不匹配行内容的文件名，等价于标志位-vl；增加标志位-n，会额外打印匹配行内容在文件中的行数；增加标志位-h，在打印时不会输出匹配行所在的文件名，在匹配行内容相同时，仍然会作为一行打印出现，出现重复的行内容。

![alt text](../../assets/image/notes_by_myself/UsingVScode/image-4.png)

##### 正则表达式

正则表达式被大多数高级编程语言和shell所使用，但它们的语法细节可能有所不同，此处所介绍的正则表达式内容范围限定在POSIX（Portable Operating System Interface，可移植操作系统接口）标准中。

二十六个英文字母和十个阿拉伯数字是常用的字符，没有在正则表达式中被赋予特殊含义，它们仅表示一个对应的字符。

一些符号在正则表达式中被赋予了特殊的含义，它们被称为元字符，英文句号，或者说一个点`.`表示一个任意普通字符，它可以匹配二十六个字母和十个阿拉伯数字中的任一字符。

###### 锚点符号

脱字符`^`和美元符号`$`被作为匹配位置的锚点，在正则表达式开头放置脱字符，表示模式字符串匹配行内容的开头位置；结尾放置美元符号，表示模式字符串匹配行内容的结尾位置。`^test`这段正则表达式可以匹配到`test`，而匹配不到`1test`；`test$`可以匹配到`test`，而匹配不到`test1`。脱字符和美元符号可以同时使用，表示要匹配与模式字符串完全相同的行内容，`^test$`，只能匹配`test`，哪怕是test字符串位于文本文档结束处，`test `也无法匹配到。

为了避免不必要的麻烦发生，如果您使用vim编辑器，可以在.vimrc文件中增加vim命令`:set list`，这会使得使用vim编辑器编辑文本文档时，每行的末尾都有一个美元符号`$`表示行终，除此之外，您还可以自定义一些空白符号在vim编辑器中的表示，开启list后，可能存在一个问题，tab制表符将以“^I”的形式显示，影响制表符缩进视觉效果，您可以在该命令后追加`:set listchars=eol:$,tab:\ \ `，这会让行终符号使用`$`绘制，默认长度为一个字符，tab使用空格进行绘制，空格数量并不会影响制表符的使用（比如当前光标位置距离相邻的下一个制表位的距离为3个字符，不会出现按下制表符键，制表符占用4个字符的情况产生），制表位默认每8个字符长度设置一位，通过`:set tabstop=<number>`可以调整制表位的插入步长。特别地，tab至少要用两个至多用三个单字符长度符号设置，否则vim载入时会提示命令参数错误。此类程序的配置或rc文件，都可以通过一个内建函数source，无需等待程序重启时更新载入的配置或rc文件，手动更新文件改动，您可能有时会看到rc文件前仅有一个`.`，`.`与source命令为同义命令，都为bash内建函数。

rc即run command，指的是程序在正式执行前，自动执行的一些指令，常用于运行一些个性化配置命令，命名起源于上个世纪的Unix时代。

脱字符这个名字来源于打字机时代，用来插入正文中表示此处存在字符缺漏，有兴趣的读者可以自行了解。

脱字符在中括号中开头表示“非中括号内的字符”，比如`[^ab]`的含义为不是字符a和b的一个字符。非开头部分，则仅表示一个普通的文本字符，比如`[a^b]`的含义为字符a、^和b中的一个字符。据此，读者应该也能够看出，中括号的含义为“范围内的一个字符”。

###### 范围内字符

使用中括号[]，可以表示一定范围内的一个字符，中括号中特定位置的字符会有特殊含义，比如中括号开头的脱字符^，中括号中非开头和结尾位置的连字符-。

脱字符已经在上述内容中提及。连接两个字符的连字符会表示一定范围内的字符，比如[1-9]表示一个属于1-9之间的阿拉伯整数，十个阿拉伯数字的顺序很好理解，0~9，一般总按大小从小到大。但有关英文字母的排序，则因为历史原因，存在字典序和ASCII序两种，前者将26个英文字母大小写交替排列，`aAbB...zZ`，后者将英文字母大小写分别整理成两个不同的序，`AB..Z`和`ab..z`，这就导致[A-Z]会因为语言设置的不同，而出现不同的拓展结果，如果按照字典序，拓展结果反而会包含很多小写字母。

使用命令`locale`可以查询当前bash中有关语言字符集相关的设置，使用的基本形式为`locale`。locale是英文中的名词，表示某个地区或具有特定语言、文化习惯的环境。

在打印出的设置中，LC_COLLATE表示字符排序规则，collate意为校对；LC_CTYPE表示字符分类规则；LC_TIME表示日期和时间格式；LC_NUMERIC表示数字格式；LC_MONETARY表示货币格式；LC_MESSAGES表示程序消息所使用的语言；LC_ALL则表示上述所有设置使用的语言，若LC_ALL与上述设置不同，则LC_ALL会覆盖上述设置作为实际使用的语言格式。

bash默认使用变量`LANG`存储当前语言，使用`echo $LANG`即可查看该变量的值，如果您的变量值为C.UTF8，则说明locale是C语言规定，而不依赖具体国家，UTF8则为C语言规定的locale中的UTF-8版本，具有对UTF-8编码的兼容性，事实上C locale就是POSIX locale,C.UTF8的程序消息等仍然选用英语字符打印；除了LANG，如果bash打开了globasciiranges属性，[A-Z]仍会被解释为ASCII序，使用命令`shopt(show option) globasciiranges`可以查看该选项是否打开，若bash打印on，则该功能开启，绝大多数情况下，该选项默认开启。

如果您的locale为欧美地区，如en_US.UTF-8，en_GB.UTF-8等，那如果没开启globasciiranges，您的计算机大概率对[A-Z]的解释是字典序AbB..zZ，执行以下程序，您可以方便地测试。

```bash
for c in A B a b; do
    [[ $c == [A-Z] ]] && echo "$c"
done
```

同样是历史遗留原因，POSIX将正则表达式分为基本正则表达式和拓展正则表达式。上述正则表达式语法为基本正则表达式(Basic Rugular Expression,BRE)，仅包括通配符.，锚点符^和$，范围字符匹配[]，以及中括号中的特定位置的脱字符表示范围取反，连字符表示约定俗成的范围简写。

后续语法内容则都是拓展正则表达式(Extended Regular Expression,ERE)的语法内容。为grep程序增加标志位`-E`或使用`egrep`程序即可使用拓展特性，也可以在BSE中使用转义字符将ESE中的元字符转义，从而使用ESE特性。

例如在ESE中`?`表示邻接的前字符或字符串不出现或出现1次，而BSE中则无该用法，但在`?`前增加反斜杠，`\?`则能以ESE的元字符用法使用它。

###### 量词

ESE中的拓展特性集中在量词元字符，分别为`?`、`*`、`+`和`{}`。？的含义已在前述内容叙述，`a?`表示目标字符串中字符a出现一次或不出现，b和a都可以被`a?`匹配到，而aa则不会被匹配；*的含义为前方的字符或字符串出现任意次或不出现，`a*`表示目标字符串中a字符连续出现任意次或不出现，任意字符串都能被匹配到；+的含义为前方的字符或字符串连续出现至少一次，`a+`表示目标字符串中至少出现一个a，a和aa都会被匹配，而b无法被匹配到。

`{}`括号则允许用户自定义前方字符或字符串出现的次数范围，`{a,b}`表示出现a~b次，包含a,b；`{n}`表示恰好出现n次；`{a,}`表示至少连续出现a次，包括a次；`{,b}`表示至多连续出现b次，包括b次。

无论是BSE还是ESE，圆括号`()`都可以用来包括正则表达式，让元字符将其作为一个整体作用，比如`^(aa)`表示目标字符串以aa开头；中括号当然也被元字符视作一个整体，比如`[a-c]{1,4}`表示字符a,b,c任意组成的1~4长度字符串。

###### ERE补充

除了量词的拓展，ERE还提供了BSE缺少的一种逻辑运算，或，或者说多选。和大多数情况下该符号的表示一样，ERE使用`|`符号间隔不同的匹配字符串，表示一种或的匹配关系。正则表达式`a|b`表示模式字符串中存在字符a或字符b，两侧的字符可以通过圆括号()和其他元字符形成更复杂的正则表达式用于表示一种匹配模式字符串；一个正则表达式中也允许使用多个`|`表示多种可选的匹配模式字符串。

###### vim

vim中也可以利用正则表达式搜索文本文档中的内容，基本步骤为，按下ESC进入command模式，按下:进行命令书写，输入斜杠/表示要输入正则表达式模式字符串，对其中可以产生错误解释的字符进行转义，比如我们要搜索末尾为endline的行内容，命令为`:/endline$`。vim默认情况下对POSIX正则表达式的语法，只支持BRE，而ERE则需要通过转义字符按转义特性翻译，但vim同样提供了拥有更丰富特性的正则表达式语法，在/后增加\v启用，这部分拓展特性包含了ERE中的特性，让我们无需增加转义字符，比如我们想要搜索末尾出现endline或line的行，我们可以输入命令`:/\v(endline|line)$`，除此之外，vim正则表达式拓展同时也拥有一些vim自定义的新特性。

按下Enter确定模式字符串，使用n键可以将光标移动到当前位置相邻的下一个文本匹配处开头，默认开启warpscan，循环扫描，当到达最后一个匹配文本时再按下n键，光标将移动到第一处文本匹配位置；使用`N`键，将光标移动到当前位置上一个相邻的文本匹配处开头。

输入命令`:set hlsearch`可以打开高亮搜索，会高亮显示每一处匹配的文本，输入命令`:noh`可以关闭高亮显示；输入命令`:set incsearch`，可以在输入正则表达式模式字符串时实时显示匹配的文本。可以将需要的设置命令保存在.vimrc文件中，每次使用vim时将自动执行.vimrc中的命令，需要注意的是，在.vimrc中使用双引号"作为注释符，每一行中双引号后的内容被视作注释，双引号无需闭合，以`" 注释文本`的形式使用即可。

#### find

和grep不同，find的搜索是针对文件名的，而不是文本文件中的具体内容。与locate不同，find无需维护需要确保实时性而不得不时时手动更新的数据库，find同样可以使用正则表达式匹配文件名，只需要增加标志位-regex，在其后输入被引号包裹的正则表达式作为值传入即可，基本形式为`find <path> -regex <regular_expression>`。

查找文件我们首先需要指定一个范围，作为find命令的参数，find命令会查找范围内所有符合条件的文件或文件夹，并进行预设好的批处理。这个范围由一个目录确定，搜索范围默认为包含该文件夹在内的其下所有文件和文件夹。形如`find <path>`。

我们可以增加标志位，控制筛选条件和确定批处理命令，使用`-type`标志位，传入`f`或`d`则将只查找文件或文件夹；使用`-name`标志位，则查找范围收缩至名称中含有指定字符串的文件或文件夹，允许字符串中包含通配符，包含通配符的字符串，注意转义符的搭配，以避免bash进行非预期的拓展；使用`-iname`则忽略字符串大小写，将仅部分字母大小写与字符串不同的结果也包含在搜索结果中；`-perm`可以筛选指定权限（四位八进制表示）的文件或文件夹。

读者可能疑惑find程序中-name和-regex的区别，-name会将字符串匹配仅限于文件或文件夹的名字，也就是标识符和拓展名部分，比如test.txt；而-regex则会将字符串匹配区域拓展为文件或文件夹的相对查找目录的相对地址，比如命令`find . -regex 'projects'`，当前目录下的确有一个名为projects的文件夹，但执行该命令，不会输出我们期待的./projects，而将命令更换为`find . -regex './projects'`，则成功匹配到了projects文件夹。

可以理解成，find程序-regex使用正则表达式匹配文件或文件夹的情况下，进程会使用相对地址作为匹配源字符串，同时要求模式字符串必须与源字符串一致才能算作匹配成功，相当于在我们给出的模式字符串，程序又增加了首尾两个锚点符^和$。

`-size`标志位，可以传入控制字符串用于匹配指定大小范围内的文件，控制字符串形如`<compare character><number><units of measurement>`，其中比较字符包括`+,-`和` `，加号表示匹配大于指定大小的文件，减号匹配小于指定大小的文件，不写表示匹配指定大小的文件；number则为指定计量单位下的大小；可指定的计量单位有，b（block）表示块（512B），c表示1B，w表示2B，k表示1024B，M表示1024kB，G表示1024MB。

`-maxdepth`和`-mindepth`可以从相对于搜索根目录的深度限制搜素范围，搜索根目录即紧跟在find后的目录，搜索根目录为第零层，仅包含搜索根目录本身，搜索根目录下的子文件或子文件夹为第一层，以此类推，得到搜索根目录下所有文件和文件夹的层级。maxdepth限制搜索最大深度，mindepth限制搜索最小深度，例如`find <path> -maxdepth 2 -mindepth 1 -name <name>`将只搜索指定path下匹配name的子文件夹或子文件，以及子文件夹下的子子文件或子子文件夹。

上述这些用于指示搜索条件的标志位，还可以通过逻辑运算符标志位进行连接，`-and`,`-not`和`-or`，其中，在不显式使用逻辑标志位连接时，默认使用`-and`进行标志位的连接，`-not`又可以用感叹号`!`来简写。可以使用括号`()`指明逻辑运算符的操作对象，组合更复杂的逻辑判断，实现更精确的文件搜索。需要注意，应使用转义字符`\`或其他方式，覆盖掉括号原本在bash中的含义。

此处逻辑运算是短路的，也就是只要运算出结果，就不会继续判断另一表达式的逻辑值。

除了控制搜索条件的标志位，还有处理标志位，这类flag允许用户能对搜索结果进行批处理，有一些预设好的处理，比如`-print`，存在该标志位时打印结果，默认存在该标志位；`-delete`对搜索结果执行rm命令，注意，在搜索结果包括pwd时，这会删除当前工作目录所在的文件夹；`-depth`让命令先处理文件夹下的文件，再处理文件夹，在使用`-delete`时，默认包含该flag。

`-exec`标志位可以让用户自定义批处理命令，形如`-exec <command> {} ';'`，其中，花括号为占位符，表示find搜索结果，`;`表示传入`exec`的值在此结束。这时，bash会对搜索结果逐条执行该命令，将`';'`改为`+`，bash则会将搜索结果整理成一个对象组，只执行一次指定命令。

将`-exec`改为`-ok`，会在执行自定义命令前列出相关信息，询问用户是否同意执行命令。

### 8. Shell scripting

bash即是一种与计算机系统交互的环境，同时还提供了一种编程语言bash script，您可以通过以下一个简单的脚本示例熟悉bash脚本的基本内容。

```bash
#!/bin/bash

# 这是一个简单的bash脚本

echo "Hello,world."
```

保存该文件并命名后，为该文件增加执行权限（默认文本文件没有执行权限），您可以使用命令`chmod u+x hello-world`为pwd下的hello-world文件增加所有者执行权限，接下来输入该文件的路径，`./hello-world`即可执行该脚本。

bash脚本中使用sharp或者说井号作为注释符，表示单行注释，但第一行`#!/bin/bash`并非一般的注释，而是该文本文件为一脚本的声明，`#!`被称为shebang，也就是升调符(she,sharp)和感叹号(bang)，这个名字同样有相当久的历史渊源，在此处提及仅为了读者不至于见到shebang时产生困惑。

bash脚本支持使用bash中的各种指令，包括内建函数和第三方程序，在bash脚本中，有时会书写相当长的指令，但我们希望这条指令只是在编写时呈现多条物理行，而执行时仍被当作一条逻辑行中的指令，我们可以使用转义字符转义回车换行符，也就是在换行前添加一个反斜杠\，一个示例如下。

```bash
find playground \ 
  \( -type f \
  -not -perm 0600 \ 
  -exec chmod 0600 '{}' ';' \) \
   -or \ 
  \( -type d \
   -not -perm 0700 \
   -exec chmod 0700 '{}' ';' \ 
  \）
```

在vim中使用命令`:syntax on`可以打开语法显示，vim会根据不同文本的属性(注释、关键字、参数和标志位等)，显示不同的颜色；使用命令`:set tabstop=`可以调整制表符长度，vim中默认是8个字符；使用命令`:set autoindent`可以开启自动缩进，在换行时继承上一行的缩进，使用Ctrl+D可以回退自动缩进；使用命令`:set number`可以显示绝对行数，使用命令`:set relativenumber`可以实时显示当前行的绝对行数，其余行的相对行数，使用命令`:set nonumber`，`set norelativenumber`可以分别关闭绝对行数和相对行数显示。

#### PATH变量

如果想要让我们的脚本文件能够根据文件名执行，而不用输入完整的路径，我们可以将脚本文件所在的文件夹加入bash搜索路径中或将脚本文件移入PATH变量中的文件夹，使用命令`echo "$PATH"`，bash会打印出当前所有被列入搜索路径的文件夹，如果我们想要把一个新的文件夹放入PATH变量中，可以通过在.bashrc文件中追加一条指令`export PATH=<folder-path>:"$PATH"`，export是bash中的一个内建命令，用来将普通变量导出为环境变量，供当前bash和bash子进程读取，等号前的PATH即我们新定义的一个变量，folder-path是我们想要添加文件夹的绝对路径，允许使用`~`，但在使用`~`时建议只更改当前用户目录下的.bashrc文件，`:`是PATH变量中用于间隔不同目录的符号，在打印PATH变量时我们也可以看到，"$PATH"即原本的PATH环境变量，该指令更新了PATH环境变量，在变量最开头新增了一条目录。

### temp stash

#### touch

我们之前提到`mkdir`命令可以创建文件夹，`touch`命令则可以用来创建文件，touch的本意是触碰，若作为参数传入touch的文件存在，则会将文件访问、修改等最新操作时间更改为当前时间，使用命令`stat <file|folder>`可以展示文件或文件夹更详细的信息，当然也包括文件相关操作的最新时间。

stat命令展示的信息中，modify监视的操作是change监视操作的子集，如果文件内容被更改，则会更新最近modify时间mtime，除了文件内容被更改，如果文件元数据遭到了修改，则最近change时间ctime也会更新。

但是若文件不存在，touch则会创建相关文件。

### codex CLI
可能有读者认为，在现在这样一个GUI普及的时代，CLI的用处似乎不太大了，到目前为止，有关bash的内容，除了能快捷地管理文件系统和处理文本，似乎也没有什么独特的？但我们现在可以给出一个很可能对你有帮助的CLI应用，codex CLI，也就是命令行界面下的codex，如果你苦恼于chatgpt desktop的某些莫名其妙的设置，那你不妨试试codex CLI。

但在开始前，请读者注意，codex CLI到本笔记最新撰写时间为止，仍然相当不完善，需要读者有相应的心理预期。

在介绍其使用前，需要声明，下述所有内容中以`codex`开头的命令都是codex CLI的命令，用于在CLI中执行；以斜杠`/`开头的命令都是codex TUI的命令，用于在会话(session)界面中执行。在之后的内容中这一点不会特别强调，希望读者在阅读正文时，时刻清楚这一点。

由于本人的用语习惯，会话和对话往往会混用，它们总是指向同一个概念，codex CLI的session，也就是chatgpt work和codex。

codex CLI也有daemon（守护）进程，用于为会话进行统一服务和管理，默认安装codex CLI，daemon自动运行。基本介绍就到此为止，请按需阅读正文吧。

#### 基本使用

codex TUI界面有大量的快捷键提示，会话TUI命令输入`/`也会有包括命令注释的候选框，大部分普通操作按照CLI消息和TUI命令候选框即可完成，此处不再赘述。

##### 下载

在Linux系列系统中，安装node.js（一个集成的javascript运行环境）和npm（node默认的包管理应用），运行命令`npm install -g @openai/codex`，标志位`-g`意为`--global`，全局安装，不在当前node project中安装，而是在系统目录下安装，包含`@`的报名表示这是一个作用域包，根据`openai`区分子名（codex）相同的包，有效地避免了全局安装下包名相同的问题。如果没有`node`，命令行会给出安装命令，不同的Linux分发版使用的命令有所不同。

安装完成后（需要稳定的境外网络），命令行界面会给出在当前命令行或新命令行下打开codex的命令，按照提示执行即可。运行codex CLI后进入的页面称为TUI（terminal user interface），区别于CLI，TUI是每个应用自行创建的定制CLI界面。选择api或账号方式登录，即可开始codex CLI的使用。

##### 对话移植

codex CLI只支持识别desktop中的chatgpt work或codex对话，若读者使用CLI和desktop app在相同的系统中，比如都在macOS或Windows中，一般CLI会自动读取在本地存储的会话，能够保持与desktop中会话的同步，在terminal中使用命令`codex resume --all`即可查看所有读取到的对话。但是，如果读者在同一系统中安装，比如在Windows中安装了desktop，在WSL中安装了codex CLI，则使用命令`codex resume --all`进入TUI，会话会显示为空。

鉴于不同系统下，openai存储会话的配置可能有所不同，小编在此处仅介绍一种在WSL和Windows间移植对话的方法（仅实践了Windows->WSL），同时对话仅为在其他系统种复制一个副本，会话中的对话记录不会在Windows和WSL间同步，两者的会话是独立的。小编由于不再使用chatgpt desktop，在CLI中进行chatgpt work和codex，在web进行chatgpt chat，所以只采用了这种折中方法，其他能够同步的方法有待探索。

在此处先按下不表，等小编整理下命令。

##### 会话管理

直接执行命令`codex`会创建一个空会话（session），以当前目录为工作目录，开始进行对话。对话暂时告一段落，退出时若要保存，则需要在退出TUI后，按照CLI的提示信息，使用`codex resume <id|label>`的形式保存会话，参数可以是由数字、字母和短横杠组成的会话id，也可以是在TUI中使用命令`/rename`为会话创建的label，使用`/rename <name>`即可将当前会话命名为name。

之后想要继续该会话，若已位于该会话的工作目录，使用命令`codex resume`即可看到；若不在，则可以使用`codex resume --all`查看所有保存的会话，参数`--all`等同于resume sessions界面将过滤条件filter从`pwd`切换到`all`，如下图所示。

![alt text]({{ '/assets/image/notes_by_myself/UsingVScode/image.png' | relative_url | uri_escape }})

如果我们不想继续该会话，可以在对话TUI中使用命令`/delete`，选择Yes，删除该会话并退出，或者使用命令`codex delete <id|label>`，也可删除指定id或label的会话。如果读者自定义了会话名，显然得知label，但如果读者没有自定义会话名，id则依赖退出会话后的CLI消息得知，一个CLI消息示例如下图所示，值得注意的是，按照消息提示的方式，通过`codex agents`进入会话管理页面，对`untitled task`按下x停止执行并不会删除会话文件，仅仅是停止任务而已。而在特定情况下，这个CLI消息是不会加载的，这种情况下获取id的方式见下。

![alt text]({{ '/assets/image/notes_by_myself/UsingVScode/image-1.png' | relative_url | uri_escape }})

在daemon没有完成初始载入，也就是终端标题正在进行方形加载时，退出会话，CLI消息不会正常加载，如下图所示。

![alt text]({{ '/assets/image/notes_by_myself/UsingVScode/image-2.png' | relative_url | uri_escape }})

这种情况下，要想删除该会话，需要使用`codex agents`进入会话管理界面，选中`untitled task`，按下回车进入，这会弹出以下错误。这是正常的，因为该会话没有历史对话，缺少rollout文件（可以理解为历史对话文件）载入，导致无法重新进入会话。

![]({{ '/assets/image/notes_by_myself/UsingVScode/image-3.png' | relative_url | uri_escape }})

图中红下划线标出的内容，即该空白会话的id，通过`codex delete <id>`的形式即可删除该会话对应的初始文件。

除了普通会话，codex CLI中还有大量internal会话，包括用于自动审查模型申请是否通过的Guradian session，还有一些从desktop移植过来的会话保存的记忆（此处记忆指的对模型输出进行的统一要求，类似于agent.md文件的作用）。这些会话，目前codex CLI没有提供统一的展示入口。小编后续会将扫描会话的python脚本下载链接放于此处。

执行该脚本即可扫描出当前系统用户.codex文件夹下的所有会话，并根据其中的元数据对会话进行分类。增加标志位`--search <label>`允许通过会话名片段和完整会话名进行搜索；增加标志位`--limit <number>`对会话数number进行控制；增加标志位`--show-path`会额外展示会话文件的路径；增加标志位`--include-internal`会展示所有会话；增加标志位`--json`会以规定格式输出会话记录；增加标志位`--home <abs-path>`可以额外增加进行会话搜索的目录。

下方的表格展示了会话名称来源。

英文|中文|显示结果
:-:|:-:|:-:
Custom|自定义|Custom-自定义
Database Name|数据库名称|Database Name-数据库名称
Database Title|数据库标题|Database Title-数据库标题
First User Message|首条用户消息|First User Message-首条用户消息
Fallback|默认生成|Fallback-默认生成
Archived|归档|Archived-归档
Internal|内部|Internal-内部


#### 固定会话的工作目录

在进行不同的工作时，有些session我们希望无论当前工作目录是哪，它都有一个固定的工作目录；而有些，我们则希望它能根据当前工作目录的切换而切换，以方便在一个session中读取多个文件夹下的文件。

比如一个文稿处理工作，我们希望chatgpt能够从读取文件，提取出我们想要的信息或进行我们希望进行的较复杂的批处理，我们就希望它能够跟随当前工作目录更改。

默认全局设置下，session会固定第一次创建该会话时的目录为工作目录，我们可以通过更改~/.codex文件，让所有会话都在打开时将工作目录切换为当前目录，但这不太符合我们的需求。

我们可以在~/.bashrc下定义一个新函数，当我们输入函数名时，其执行

```
codex-pwd() {
    codex -c 'tui.resume_cwd="current"' resume "$@"
}
```

其中，`-c`表示执行该命令时，增加额外的配置要求，`$@`为执行该命令时传入的参数。修改并保存好bash配置文件后，使用`source ~/.bashrc`命令，让bash重新载入新的配置文件以应用更改，使用`type codex-pwd`命令，观察bash能否正常将其视作一个函数。

之后我们就可以通过`codex-pwd <session-id|session-name>`，打开一个以当前目录为工作目录的会话，由于该函数调用的是codex命令，所以session既可以通过一长串的id识别，也可以通过用户自定义的session名称识别。