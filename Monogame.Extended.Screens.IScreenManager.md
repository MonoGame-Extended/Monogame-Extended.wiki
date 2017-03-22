# IScreenManager
An interface through which one can access the `T FindScreen<T>() where T: Screen` method inside the ScreenComponent class.

    public interface IScreenManager
    {
        T FindScreen<T>() where T : Screen;
    }
