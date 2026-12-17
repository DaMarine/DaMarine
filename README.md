# Piers Williams

Product Manager, formerly Senior Site Reliability Engineer, at Ping Identity.
Lead DevOps Engineer at Aveni, and a software engineer at IBM.

## HuskSync

Currently maintaining [HuskSync](https://github.com/WiIIiam278/HuskSync), an open-source plugin (~300 stars) that synchronises
player data as they move between Minecraft servers, using Redis and a database of choice.
I took over in June 2026 to get the plugin updated with some critical fixes, and have now shipped several releases and
merged [50+ pull requests](https://github.com/WiIIiam278/HuskSync/pulls?q=is%3Apr+author%3ADaMarine+is%3Amerged).

Most fixes are focused on data consistency: making sure data isn't lost or rolled back when
servers shut down, restart or race each other.

- [#731](https://github.com/WiIIiam278/HuskSync/pull/731) Validate snapshot timestamps to prevent stale Redis writes
- [#733](https://github.com/WiIIiam278/HuskSync/pull/733) Improve database saves for server shutdowns, restarts, and player rejoins
- [#741](https://github.com/WiIIiam278/HuskSync/pull/741) Fix queued DISCONNECT saves lost during server shutdown
- [#764](https://github.com/WiIIiam278/HuskSync/pull/764) Fix lockstep check-ins removing another server's checkout
- [#775](https://github.com/WiIIiam278/HuskSync/pull/775) Fix late world saves overwriting disconnect saves

## Also

- [Slabserver](https://slabserver.org), a Minecraft community I've helped run since 2015. I write its plugins,
  Discord bots, ops tooling, and website.
- Several contributions to [DiscordSRV](https://github.com/DiscordSRV/DiscordSRV/pulls?q=is%3Apr+author%3ADaMarine)
  and [Uniform](https://github.com/WiIIiam278/Uniform/pulls?q=is%3Apr+author%3ADaMarine).
- [PolestarObserver](https://github.com/DaMarine/PolestarObserver) watches Polestar UK's used-car stock and
  sends phone alerts for new cars, price drops and sales.
- Several other (private, for now) projects...


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=DaMarine&show_icons=true&hide=stars&hide_rank=true&card_width=400&line_height=21&disable_animations=true&border_radius=6&bg_color=0d1117&title_color=4493f8&text_color=f0f6fc&icon_color=9198a1&border_color=3d444d">
    <img height="150" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=DaMarine&show_icons=true&hide=stars&hide_rank=true&card_width=400&line_height=21&disable_animations=true&border_radius=6&bg_color=ffffff&title_color=0969da&text_color=1f2328&icon_color=59636e&border_color=d1d9e0">
  </picture>
  <a href="https://github.com/WiIIiam278/HuskSync">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=WiIIiam278&repo=HuskSync&description_lines_count=3&disable_animations=true&border_radius=6&bg_color=0d1117&title_color=4493f8&text_color=f0f6fc&icon_color=9198a1&border_color=3d444d">
      <img height="150" alt="HuskSync" src="https://github-readme-stats.vercel.app/api/pin/?username=WiIIiam278&repo=HuskSync&description_lines_count=3&disable_animations=true&border_radius=6&bg_color=ffffff&title_color=0969da&text_color=1f2328&icon_color=59636e&border_color=d1d9e0">
    </picture>
  </a>
</p>
