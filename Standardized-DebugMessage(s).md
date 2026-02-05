## Example Implementation
```cs
class MyExampleClass : MonoBehavior
{
#region Unity Editor
  [SerializeField] private DebugMessages debugMessages ;
#endregion


#region Test Event
  public void MyTestEvent(Context ctx)
  {
    debugMessages?.onTestEvent.TryInvoke() ;
    /*
     * Your code here.
     */
  }
#endregion


#region DebugMessages
  [Serializable]
  class DebugMessages
  {
    [SerializeField] public DebugMessage onTestEvent ;
  }
#endregion
}
```