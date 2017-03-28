Below is the release plan for the EBU-TT Live interoperability toolkit. For details about the components and implementation details, please see the [[Components]] page.
<table>
           <tr>
                <th>#</th>
                <th>Source</th>
                <th><span style="color: rgb(0,0,0);">Processor</span></th>
                <th>Consumer</th>
                <th>Validator</th>
                <th>Carriage</th>
            </tr>
            <tr>
                <td>0</td>
                <td colspan="5">
                    <p>Assemble and brief the developers.</p>
                    <p>Write guidelines for contributors: explain the basic architecture, MVP, clarify what it isn't.</p>
                    <p>Assign roles.</p>
                    <p>Create Github repository.</p>
                </td>
            </tr>
            <tr>
                <td><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/1">1</a></td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#fixed-input-producer">Fixed input producer</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#reference-clock">Reference clock</a></p>
                </td>
                <td>&nbsp;</td>
                <td><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#simple-part-3-consumer">Simple Part 3 consumer (XML validation)</a></td>
                <td><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#xsd">XSD</a></td>
                <td></td>
            </tr>
            <!-- Release 2 -->
            <tr>
                <td><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/2">2</a></td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#user-input-producer">User input producer</a></p>
                </td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#distributor-node"><span>&nbsp;</span>Distributor node</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#buffer-delay-node">Buffer delay node</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#retiming-delay-node">Retiming delay node</a></p>

                </td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#semantic-validator">Simple Part 3 consumer (Semantic validation)</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#ebu-tt-d-encoder">EBU-TT-D encoder</a>
                    </p></td>
                <td>&nbsp;</td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#websocket-carrier">WebSocket carrier</a></p>
                </td>
            </tr>

            <!-- Release 3 -->
            <tr>
                <td><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/3">3</a></td>
                <td>                    
                </td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#handover-node">Handover node</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#buffer-variable-delay-node">Buffer variable delay node</a></p>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#retiming-variable-delay-node">Retiming variable delay node</a></p>

                </td>
                <td>
                </td>
                <td>
                </td>
            <td>
                </td>
            </tr>

<tr>
    <td colspan="6"><hr/></td>
</tr>
            <!-- Release 4 -->
            <tr>
                <td><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/4">4</a>
                </td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#part-1-cued">Part 1 cued</a></p>
                </td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#simple-noise-introducer">Simple noise introducer</a></p>
                </td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#archiver">Archiver</a></p>
                </td>
                <td>
                </td>
                                <td>
                </td>
            </tr>
            <!-- Release 5 -->
            <tr>
                <td><a href="https://github.com/ebu/ebu-tt-live-toolkit/milestone/5">5</a></td>
                <td>
                </td>
                <td>
                    <p><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#complex-noise-introducer">Complex noise introducer</a></p>
                </td>
                <td>
                </td>
                <td><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#downstream-validator">Downstream validator</a></td>
                <td>
                </td>
            </tr>
  <tr><td colspan="6">Implementation of the following components is dependent on additional resources. Contributions are welcome.
<ul>
                    <li>EBU-TT-D Validator for the <a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#ebu-tt-d-encoder">EBU-TT-D Encoder</a></li>
                    <li><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#teletext-to-part-3">Teletext to Part 3</a></li>
                    <li><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#sdi-carrier">SDI carrier</a></li>
                    <li><a href="https://github.com/ebu/ebu-tt-live-toolkit/wiki/Components#rtp-carrier">RTP carrier</a></li>
</ul>
</td>
</tr>
</table>