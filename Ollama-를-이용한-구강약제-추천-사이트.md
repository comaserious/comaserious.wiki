llama 3.5 를 이용해서 OpneAI 가 아닌 llm 을 이용하여 서비스를 제공할 계획입니다.


>issue
>2024/11/23 langchain_ollama 에서 업데이트가 있어서 chatOllama 를 실행시 ['message']['tool_calls'] NoneType 오류 가 발생

# ollama 를 사용해보자

ollama 는 마치 docker 와 비슷한 매커니즘을 가지고 있다

우선 llama 모델을 생성하고 해당 모델을 ollama 에 생성한다.
<br>
```
ollama create <model_name> -f Modelfile
```

<model_name> 은 내가 앞으로 호출할 모델의 이름을 지정하는 것이다.

-f Modelfile 을 읽게다는 것이다.

여기서 Modelfile 이 매우 중요하다

ollama docs :
https://github.com/ollama/ollama/blob/main/docs/modelfile.md

Modelfile 은 어떠한 모델을 읽을 것인지 그리고 읽은 모델에서 어떻게 사용할 것인지 작성한 파일이다.

```
FROM <Model_file>
```



반드시 어떠한 모델인지 모델의 상대경로값을 작성한다.(무조건 있어야 한다)



# langserve 를 통해서 ollama 를 실제로 사이트에 구현하고 대화를 생성해보자

