# Writing Testable Services

TODO(iannucci): add more detail
  * `service.ServiceInterface`
  * `service.Get(context.Context)`
  * `service.SetFactory(context.Context, func(context.Context) ServiceInterface) context.Context`
  * `service.Set(context.Context, ServiceInterface) context.Context`
  * `serviceImpl.Enable(context.Context)`  // add e.g. db connection info to context
  * `serviceImpl.Use(context.Context)`     // enable service.Get to work