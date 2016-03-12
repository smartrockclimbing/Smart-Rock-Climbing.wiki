    ////////////////////////////////////////////////////////////
    // Routes
    ////////////////////////////////////////////////////////////

    # Users
    PUT    /users/create            controllers.UsersController.createUser()
    POST   /users/login             controllers.UsersController.login()
    POST   /users/update            controllers.UsersController.updateUser()
    GET    /users/get               controllers.UsersController.getProfile()
    DELETE /users/delete            controllers.UsersController.deleteUser()

    # Climbs
    PUT    /climbs/create           controllers.ClimbsController.createClimb()
    GET    /climbs/get/id/:id       controllers.ClimbsController.getClimbById(id: Long)
    GET    /climbs/get/:start/:end  controllers.ClimbsController.getClimbsInRange(start, end)
    GET    /climbs/get/all/         controllers.ClimbsController.getAllClimbs(id: Long)
    DELETE /climbs/delete/:id       controllers.ClimbsController.deleteClimb(id: Long)

    # Routes
    PUT    /routes/create           controllers.RoutesController.createRoute()
    GET    /routes/get/id/:id       controllers.RoutesController.getRouteById(id: Long)
    GET    /routes/get/gps/:id      controllers.RoutesController.getRouteByGPS(location)
    GET    /routes/get/all/         controllers.RoutesController.getAllRoutes()
    DELETE /routes/delete/:id       controllers.RoutesController.deleteRoute(id: Long)


    ////////////////////////////////////////////////////////////
    // Users Controller
    ////////////////////////////////////////////////////////////

    // Sets user id in session
    // User info contained in POST data
    public static Response createUser();

    // Sets user id in session
    // Authentication info contained in POST data
    public static Response login();

    // Returns JSON in response
    // User info contained in POST data
    public static Response updateUser();

    // Returns JSON in response
    public static Response getProfile();

    // Returns result in response
    public static Response deleteUser();


    ////////////////////////////////////////////////////////////
    // Climbs Controller
    ////////////////////////////////////////////////////////////

    // Returns new climb id in response
    // Climb info contained in POST data
    public static Response createClimb();

    // Returns JSON in response
    // Only climbs for authenticated user are returned
    public static Response getClimbById(unsigned long climbId);

    // Returns JSON in response
    // Only climbs for authenticated user are returned
    public static Response getClimbsInRange(String start, String end);

    // Returns JSON in response
    // Only climbs for authenticated user are returned
    public static Response getAllClimbs();

    // Returns result in response
    // Only climbs for authenticated user can be deleted
    public static Response deleteClimb(unsigned long climbId);


    ////////////////////////////////////////////////////////////
    // Routes Controller
    ////////////////////////////////////////////////////////////

    // Returns new route id in response
    // Route info contained in POST data
    // Only admins can create routes
    public static Response createRoute();

    // Returns JSON in response
    public static Response getRouteById(unsigned long routeId);

    // Returns JSON in response
    public static Response getRouteByGPS(String location);

    // Returns JSON in response
    public static Response getAllRoutes();

    // Returns result in response
    // Only admins can delete routes
    public static Response deleteRoute(unsigned long routeId);