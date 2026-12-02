FROM ghcr.io/rocker-org/devcontainer/geospatial:4

RUN R -e "install.packages(c( \
  'rjson', \
  'flexdashboard', \
  'plotly', \
  'DT', \
  'leaflet.providers', \
  'shiny', \
  'tm', \
  'wordcloud', \
  'tidytext' \
), repos='https://cloud.r-project.org/')"