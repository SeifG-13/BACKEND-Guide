# Data Transfer & Mapping — Interview Questions

**Q: What is a DTO and why not return entities directly from APIs?**
> A DTO (Data Transfer Object) is a class that shapes data for transfer between layers. Returning entities directly exposes: sensitive fields (password hashes), internal structure (circular references), database schema changes break the API contract. DTOs decouple the API surface from the domain model.

**Q: What is the difference between Mapster and AutoMapper?**
> Both auto-map between types. Mapster is faster (benchmark-proven), requires less configuration, uses `Adapt<T>()`. AutoMapper uses Profiles for configuration, has `ProjectTo<T>()` for EF Core, and is more established. Both support DI and custom mappings.

**Q: What is Projection and why is it better than mapping?**
> Projection maps data at the SQL level — the database only returns the needed columns. `Select(p => new ProductDto(...))` generates optimized SQL. Regular mapping loads full entities into memory first, then maps — wasting bandwidth and memory for unused fields.

**Q: When would you use manual mapping over AutoMapper/Mapster?**
> When: mapping is simple (few properties), you want full control and transparency, you don't want a library dependency, or in performance-critical paths. Manual mapping using extension methods (`ToDto()`) is explicit and has zero reflection overhead.

**Q: Should you have separate DTOs for Create, Update, and Read?**
> Yes. CreateDto omits Id (server generates it). UpdateDto may have nullable fields (partial update). ReadDto/Response includes computed fields. This prevents over-posting attacks (client can't set Id or IsAdmin) and gives clear API contracts.

**Q: What is over-posting and how do DTOs prevent it?**
> Over-posting is when a client sends extra fields (like `IsAdmin: true`) that the server shouldn't accept. If you bind directly to the entity, those fields get set. DTOs only include fields the client should provide — extra fields are ignored.

**Q: How do you handle nested object mapping?**
> AutoMapper/Mapster auto-map nested objects if types match or have configured maps. For flattening: `ForMember(d => d.CategoryName, o => o.MapFrom(s => s.Category.Name))`. For projection, use `.Select()` with nested anonymous types or DTOs.

**Q: What is the difference between `ProjectTo` and `Map` in AutoMapper?**
> `Map` loads entities into memory, then maps in C#. `ProjectTo` translates the mapping into a SQL SELECT — only fetches needed columns. Always prefer `ProjectTo` for read queries from EF Core to avoid loading unnecessary data.
