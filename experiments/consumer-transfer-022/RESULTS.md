# Shared dependencies identified in fresh application releases

Eighteen application releases nominated ten shared dependencies. Four had a confirmed public provider and at least two separate downstream owners in this frame. One was outside the registered subject scope. The other three were tqdm, emcee and corner. **No new matched library–consumer pair entered generation.** There are zero new model decisions and no scored model failures in this frame.

| Prospective library | Original provider and consumer results |
| --- | --- |
| tqdm | Its release specifies a different original pytest filename pattern and two required pytest plugins. The source and wheel agreed on all production modules. Loading the pinned test plugins enabled four complete modules to pass twice. Their captures or internal line counts varied, so none met the original stability gate. In a separately specified check the pandas module preserved all eight original case outcomes and captures and all 58 direct provider entries on five runs. Internal line counts varied from 171,219 to 171,630. None of the four preassigned downstream release candidates qualified. |
| emcee | The original provider suite qualified. Speedyfit's source tests needed an external astrophysical data grid, and the gcmicrolensing wheel contained a Linux-specific compiled extension. No independent pair qualified. |
| corner | The original provider environment could not complete the full gate within the offline isolation requirements. The two preassigned application releases were Speedyfit and gcmicrolensing. |

Of tqdm's four candidate consumers, the gcmicrolensing wheel was platform-specific. The spxquery source distribution lacked original tests and its release tag differed from its wheel in executable Python. Roboflow required unavailable native OpenCV and AVIF dependencies. Speedyfit had no identified ordinary static call to tqdm under the original rule. The secondary provider gate left the held-out consumer requirements intact.
