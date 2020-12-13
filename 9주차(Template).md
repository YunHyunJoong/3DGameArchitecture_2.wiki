# 9주차(Template)
Template패턴을 활용해서 엔진의 뼈대를 구축하고 main문의 코드를 최대한 최소화

```c++
main.cpp

    FileManager* filemgr = FileManager::instance();
	Time* time = new Time();

	Renderer* renderer = Renderer::instance();

	NonRenderableObject* non_render_obj = new NonRenderableObject();

	Human* human = new Human();

	renderer->init();

	while (true)
	{
		renderer->renderClear();

		renderer->render();

		if (time->isRenderTiming())
		{
			renderer->update();
		}

		renderer->renderOff();
	}

	human->shutDown();
	renderer->shutDown();

	delete human;
	delete non_render_obj;

	return 0;
```

IInit.h, IIUdater.h, IRender.h, ICleanUp.h 를 사용해서 template을 적용할 함수들을 인터페이스로 처리함.