
**Indentation:** 2 spaces

```cs
/// <remarks>
///   <para>
///     Author: name / <a href="mailto:email@domain.com">email@domain.com</a>
///   </para>
///   <para>
///       Issue: <a href="https://github.com/orgs/PIP-2026/projects/1/views/1">link to issue</a>
///   </para>
///   <para>
///     Usage/meta information for teammates.
///   </para>
/// </remarks>
/// <summary>
///   short summary
/// </summary>
public class Dummy
{
  /// <remarks>
  ///   <para>
  ///       Author: name / <a href="mailto:email@domain.com">email@domain.com</a>
  ///   </para>
  ///   <para>
  ///     Issue: <a href="https://github.com/orgs/PIP-2026/projects/1/views/1">link to issue</a>
  ///   </para>
  ///   <para>
  ///     Usage/meta information for teammates.
  ///     <br/>Is this member's existence justified?
  ///   </para>
  /// </remarks>
  /// <summary>
  ///   short summary of this member
  /// </summary>
  /// <value>the range of potential valid values this member represents</value>
  public float ExampleProperty { get; private set; }

  /// <remarks>
  ///   <para>
  ///     Author: name / <a href="mailto:email@domain.com">email@domain.com</a>
  ///   </para>
  ///   <para>
  ///     Issue: <a href="https://github.com/orgs/PIP-2026/projects/1/views/1">link to issue</a>
  ///   </para>
  ///   <para>
  ///     Usage/meta information for teammates.
  ///     <br/>Is this member's existence justified?
  ///   </para>
  /// </remarks>
  /// <summary>
  ///   short summary of this member
  /// </summary>
  /// <param name="parameter">what </param>
  /// <returns>what is the output of this member</returns>
  /// <exception cref="Exception">which exception can / does this member throw</exception>
  public string ExampleMethod(int parameter)
  {
    if( parameter == 0 )
      throw new Exception($"Oopsie woopsie, the value {parameter} for 'parameter' is not allowed! This is because of reasons. Do something else instead.") ;

    return string.Empty ;
  }
}
```