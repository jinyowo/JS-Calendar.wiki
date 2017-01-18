### * format  
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

> * __type__  
> feat (feature) : 새로운 기능 추가  
fix (bug fix) : 사용에 영향이 있는 버그 수정  
docs (documentation) : 사용설명서 등의 문서 수정  
style (formatting, missing semi colons, …) : 코드 자체에 영향을 미치지 않는 컨벤션 등 수정  
refactor : 기능에 영향을 미치지 않는 코드 수정  
test (when adding missing tests)
chore (maintain) : 기타 잡일
> * __scope__ : commit이 생긴 장소(클래스, 파일, 폴더 등)  
> 
> * __subject__ : 내가 무엇을 끝냈는지에 대해 명령조로 작성(꼭 영어가 아니여도 됨)  
> ```change Readme file```, ```add gitignore file```  
> (changed, changes 와 같은 변형형이 아닌 현재형을 사용하세요.)
> (첫 알파벳을 대문자로 작성하지 마세요.)
> (끝을 마침표(.)로 끝내지 마세요.)
> * __body__ : subject의 내용 + commit내용에 대한 이유 / 이전에 내용과의 대조 등을 자세하게 작성
> * __footer__ : issue 참조, issue close
>
> (example)
> ```
> feat(directive): ng:disabled, ng:checked, ng:multiple, ng:readonly, ng:selected
> 
> New directives for proper binding these attributes in older browsers (IE).
> Added coresponding description, live examples and e2e tests.
> 
> Closes #351
> ```


### issue 참조  
* __#__(issueNum)   
* issue close keywords : __closes__ #(issueNum)

----
[출처]  
http://b.ssut.me/55  
[Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)
