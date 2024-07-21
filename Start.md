To start off you can use the updateproj.bat file if your on windows. Then open the project in Visual studio 2022.
If you linking the dll or the project you can use its libraries by include <MeCore.h>
Next You can add an event listener by using EventCaller::addEventListener(event-method, "%event-name%")
to call an event can do
Events& e("%event-name%");
e.putParam("%parameter-name%", "%param");
EventCaller::CallEvent(Events);

This would execute all events in the type until one returns false
Here is an example of adding an eventListener
for the name you can use wildcard "*", to mean anything before that, this only works using addEventListener
bool onEvent(Events& e) {
   if (e.name() == "windowsResize") {
      int nw = std::cast_any<int>(e.getParam("width");
      ME_LOG_INFO("MyLogName", "{0}", nw);
   } 
}
EventCaller::addEventListener(onEvent, "windows*");

To setup a starter app you need to do class %name% : public ME::Apllication {

}
and have 
ME::Application* ME::CreateApplication() {
	return new %classname%();
}
Finally in the Application class you can add layers by using
pushLayer or pushOverlay