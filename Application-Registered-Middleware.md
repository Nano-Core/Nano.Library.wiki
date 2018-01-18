When 


#### Feature Dependencies
* Api Client, All classes deriving from ```BaseApi``` is registered with scoped life-cycle.
* Api Versioning, 
* Hosting Middleware (Exception, ContentType)
* Mvc (QueryModelBinder, Json Serializer)
* Controllers
* View Components
* Session
* Swagger / Swashbuckle Documentation (switch)
* Logging Middleware  (switch)
* Trace Identifier Middleware (switch)
* Localizations (switch)
* Build / Migrate Database
* UseStaticFiles
* UseForwardedHeaders
* MVC MapRoute (Default)    Routing / Hosting (port, root)
* UseExceptionHandler
* UseStatusCodePagesWithRedirects


                .UseStaticFiles()
                .UseResponseCompression()
                .UseMiddleware<HttpRequestIdentifierMiddleware>()
                .UseMiddleware<HttpLoggingContextMiddleware>()
                .UseMiddleware<HttpContentTypeMiddleware>()
                .UseMiddleware<HttpExceptionHandlingMiddleware>()
                .UseSwagger(x =>
                {
                    x.RouteTemplate = $"{options.BasePath}/docs/{{documentName}}/swagger.json";
                })
                .UseSwaggerUI(x =>
                {
                    x.ShowRequestHeaders();
                    x.SwaggerEndpoint($"{options.BasePath}/docs/{options.Version}/swagger.json", $"Api {options.Version}");
                })
                .UseRequestLocalization(new RequestLocalizationOptions
                {
                    DefaultRequestCulture = new RequestCulture(options.Cultures.Default),
                    SupportedCultures = options.Cultures.Supported.Select(x => new CultureInfo(x)).ToArray(),
                    SupportedUICultures = options.Cultures.Supported.Select(x => new CultureInfo(x)).ToArray()
                })
                .UseMvc(x =>
                {
                    x.MapRoute("default", options.BasePath + "/{controller=Home}/{action=Index}/{id?}");
                })
                //.UseExceptionHandler($"/{basePath}/Home/Error")
                //.UseStatusCodePagesWithRedirects(basePath + "/Home/Error/{0}")
                ;

                //.AddApi()
                //.AddSession()
                //.AddVersioning()
                //.AddDocumentation()
                //.AddGzipCompression()
                //.AddhttpLocalizations()
                //.AddHttpContentTypeMiddleware()
                //.AddHttpContextLoggingMiddleware()
                //.AddHttpExceptionHandlingMiddleware()
                //.AddHttpRequestIdentifierMiddleware()
                //.AddMvc(x =>
                //{
                //    x.ModelBinderProviders.Insert(0, new QueryModelBinderProvider());
                //})
                //.AddJsonOptions(y =>
                //{
                //    y.SerializerSettings.NullValueHandling = NullValueHandling.Ignore;  // FEATURE: Consider as setting, only really needed for testing or to see full contract.
                //    y.SerializerSettings.ReferenceLoopHandling = ReferenceLoopHandling.Ignore;
                //    y.SerializerSettings.PreserveReferencesHandling = PreserveReferencesHandling.None;
                //    y.SerializerSettings.ContractResolver = new DefaultEntityContractResolver<Guid>(); // FEATURE: Resolve JsonContractResolver as injected service.
                //})
                //.AddControllersAsServices()
                //.AddViewComponentsAsServices()
                //.AddApplicationPart(Assembly.GetExecutingAssembly());




