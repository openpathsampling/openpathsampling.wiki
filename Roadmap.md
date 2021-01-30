This is the roadmap of target functionality for OPS 2.0 and beyond. Note that the functionality listed here is in no way intended to be the full list of functionality added before the next major release, but these are target issues. 

## OpenPathSampling 2.0

- [ ] **Replace storage**. NetCDFPlus is slow and hard to maintain with JHP no longer working on it. *Status:* SimStore has been developed, but still needs thorough testing by beta users.
- [ ] **Parallelization**. This is a major new feature to be part of the 2.0 release. *Status:* Basic parallelization in a branch, but not integrated into the existing `PathSimulator`s.
- [ ] **Full LAMMPS support**. Major feature of the 2.0 release. *Status:* Some functionality in a PR, although that may be significantly rewritten.
- [ ] **More clearly defined API for engines**. Exactly what functions are needed for what purpose; make sure that these exist for all engines when possible.
- [ ] **Remove restart from engines; simplify `iter_generate`**\*. This is overcomplicated code that needs to be cleaned up while we can do an API break. *Status:* Not started.
- [ ] **Change `Trajectory` so it doesn't inherit from `list`**\*. Originally this seemed like a cute idea, but we basically had to override every method with custom code. *Status:* Not started.
- [ ] **Move acceptance probability into details**\*. The contributions to acceptance probability, which are strangely referred to as `bias` in the code, should not be associated with a sample. They should be in the details from each stage, with the name `acceptance_probability`.

Features marked with '\*' will only be available in the `dev-2.0` branch (significant API breaks). Others will be included in 1.x releases, though sometimes in the `experimental` subpackage.


## Other big projects

* **Clean up move strategies**. Much of the confusion about strategies comes because the layers (signature, mover, group) are not actually as strictly enforced in the code as they should be. Each layer should really be a clear layer, independent from the others.
* **Clean up path movers**. Path movers should form a proper DAG, indicating the order each is visited next.
* **Better separation of trial and acceptance**. It should be possible to chain trial moves together without intermediate acceptance.
* **Clean up move changes**. There should not be so many classes of `MoveChange`. Much of the information that is encoded by the `MoveChange` subclasses should be instance variables instead.